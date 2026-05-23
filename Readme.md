# Architecture Database Pooling : Postgres + PgBouncer (Docker)

Ce dépôt fournit la configuration, l'architecture et les procédures d'exploitation pour implémenter un pooler de connexions PgBouncer devant une instance PostgreSQL multi-bases sur un VPS.

L'objectif est de réduire drastiquement l'empreinte mémoire (RAM) de PostgreSQL tout en optimisant le traitement des requêtes concurrentes via un modèle hybride (Transaction/Session).

---

## 1. Vue d'Ensemble de l'Architecture

Chaque connexion active sur PostgreSQL instancie un processus lourd (fork) consommant entre 5 et 10 Mo de RAM. PgBouncer résout ce problème en agissant comme un proxy léger (multiplexage de connexions) qui expose un port unique aux clients.

```text
                  ┌──────────────────────┐
                  │   Services Web (API) │
                  └──────────┬───────────┘
                             │ (Port 6432)
                             │ Mode : TRANSACTION (Requêtes courtes & stateless)
                             ▼
  ┌────────────────────────────────────────────────────────┐
  │                        VPS                             │
  │                                                        │
  │   ┌────────────────────────────────────────────────┐   │
  │   │              Réseau Docker Privé               │   │
  │   │                                                │   │
  │   │   ┌─────────────┐            ┌─────────────┐   │   │
  │   │   │  PgBouncer  ├───────────►│ PostgreSQL  │   │   │
  │   │   │ (Port 6432) │            │ (Port 5432) │   │   │
  │   │   └─────────────┘            └─────────────┘   │   │
  │   └────────────────────────────────────────────────┘   │
  └──────────────────────────▲─────────────────────────────┘
                             │ (Port 6432)
                             │ Mode : SESSION (Persistant pour LISTEN/NOTIFY & longs jobs)
                             │
                  ┌──────────┴───────────┐
                  │       Workers        │
                  └──────────────────────┘
```

### Stratégie de Pooling Hybride

*   **APIs & Services Web (Mode transaction)** : Les connexions physiques PostgreSQL sont libérées et réattribuées dès qu'une transaction SQL se termine (`COMMIT`/`ROLLBACK`). C'est le mode le plus performant pour l'applicatif web classique.
*   **Workers & Tâches de Fond (Mode session)** : La connexion physique reste dédiée au client pendant toute la durée de sa session. Requis pour les outils utilisant des requêtes persistantes (ex: `LISTEN`/`NOTIFY`, tables temporaires, curseurs longs).

---

## 2. Structure du Projet

```text
├── docker-compose.yml
├── .env                  # Variables d'environnement (Non versionné)
├── .env.example          # Modèle de configuration des variables
└── pgbouncer/
    ├── pgbouncer.ini     # Configuration du comportement de PgBouncer
    └── userlist.txt      # Liste des utilisateurs et hashs SCRAM-SHA-256
```

---

## 3. Définition des Configurations

### `docker-compose.yml`

Le conteneur PostgreSQL est isolé dans un réseau privé Docker (`db-tier`). Seul PgBouncer expose son port à l'hôte pour des raisons de sécurité.

```yaml
version: '3.8'

networks:
  db-tier:
    driver: bridge

services:
  postgres:
    image: postgres:16-alpine
    container_name: postgres_db
    environment:
      POSTGRES_PASSWORD: $DB_ROOT_PASSWORD
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - db-tier
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  pgbouncer:
    image: edoburu/pgbouncer:latest
    container_name: pgbouncer_pooler
    ports:
      - "127.0.0.1:6432:6432" # Accessible uniquement en local sur le VPS
    volumes:
      - ./pgbouncer/pgbouncer.ini:/etc/pgbouncer/pgbouncer.ini:ro
      - ./pgbouncer/userlist.txt:/etc/pgbouncer/userlist.txt:ro
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - db-tier
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true

volumes:
  pgdata:
```

### `pgbouncer/pgbouncer.ini`

Ici, nous déclarons des alias de bases différents pointant vers la même base de données sous-jacente afin d'appliquer des stratégies de pooling distinctes.

```ini
[databases]
# Format : alias = host=... port=... dbname=... [pool_mode=...] [pool_size=...]

# --- SERVICE : AUTHENTICATION ---
auth_api     = host=postgres port=5432 dbname=auth_db pool_size=15 pool_mode=transaction
auth_workers = host=postgres port=5432 dbname=auth_db pool_size=5 pool_mode=session

# --- SERVICE : ORDERS ---
orders_api     = host=postgres port=5432 dbname=orders_db pool_size=25 pool_mode=transaction
orders_workers = host=postgres port=5432 dbname=orders_db pool_size=5 pool_mode=session

[pgbouncer]
# Propriétés réseau
listen_addr = *
listen_port = 6432

# Authentification (Requis SCRAM-SHA-256)
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt
admin_users = postgres

# Paramètres généraux par défaut
pool_mode = transaction
max_client_conn = 2000
default_pool_size = 20

# Gestion des pics de charge
reserve_pool_size = 5
reserve_pool_timeout = 5

# Durée de vie des connexions inactives
idle_transaction_timeout = 60
```

### `pgbouncer/userlist.txt`

Contient les identifiants et les mots de passe pré-hachés par PostgreSQL.

```text
"user_auth" "SCRAM-SHA-256$16384:pGj8..."
"user_orders" "SCRAM-SHA-256$16384:zK2s..."
"postgres" "SCRAM-SHA-256$16384:ab4d..."
```

---

## 4. Guide de Déploiement

### Étape 1 : Préparation des secrets

Génère les mots de passe au format SCRAM-SHA-256 directement depuis PostgreSQL pour éviter d'exposer les secrets en clair dans `userlist.txt`.

1.  Connecte-toi à PostgreSQL :
    ```bash
    docker exec -it postgres_db psql -U postgres
    ```
2.  Exécute la requête suivante :
    ```sql
    SELECT rolname, rolpassword FROM pg_authid WHERE rolname IN ('user_auth', 'user_orders', 'postgres');
    ```
3.  Copie les chaînes résultantes et colle-les au format requis dans `./pgbouncer/userlist.txt`.

### Étape 2 : Configuration de l'environnement

Copie le fichier d'exemple et configure ton mot de passe root Postgres :
```bash
cp .env.example .env
```

### Étape 3 : Démarrage

Lance l'infrastructure via Docker Compose :
```bash
docker compose up -d
```

### Étape 4 : Connexion des services backends

Configure les variables d'environnement de tes applications clientes :

*   **API Web (Auth)** :
    ```env
    DATABASE_URL="postgresql://user_auth:mypassword@127.0.0.1:6432/auth_api"
    ```
*   **Worker de fond (Auth)** :
    ```env
    DATABASE_URL="postgresql://user_auth:mypassword@127.0.0.1:6432/auth_workers"
    ```

---

## 5. Exploitation et Monitoring

PgBouncer fournit une console d'administration virtuelle accessible comme une base de données classique.

### Se connecter à la console d'administration
```bash
psql -h 127.0.0.1 -p 6432 -U postgres -d pgbouncer
```

### Commandes clés d'administration

| Commande | Rôle |
| :--- | :--- |
| `SHOW POOLS;` | Affiche l'état d'activité, les connexions actives (`cl_active`) et en attente (`cl_waiting`). |
| `SHOW CLIENTS;` | Liste l'ensemble des clients connectés à PgBouncer avec leur adresse IP d'origine. |
| `SHOW SERVERS;` | Liste les connexions établies entre PgBouncer et PostgreSQL. |
| `RELOAD;` | Recharge la configuration `pgbouncer.ini` et `userlist.txt` à chaud sans déconnexion client. |
| `PAUSE;` | Suspend les requêtes entrantes (utile lors d'une maintenance rapide sur la DB). |
| `RESUME;` | Relance le trafic après un `PAUSE`. |

---

## 6. Sizing et Calcul des Limites (Mathématiques)

Pour éviter que PgBouncer n'échoue à ouvrir des connexions vers PostgreSQL, la limite de connexions de PostgreSQL (`max_connections`) doit respecter la formule stricte suivante :

$$ \text{max\_connections (Postgres)} \ge \sum (\text{pool\_size de chaque base définie}) + \text{reserve\_pool} + \text{marge de sécurité} $$

Dans cette configuration :
*   **Connexions maximales PgBouncer** : $15 \text{ (auth\_api)} + 5 \text{ (auth\_workers)} + 25 \text{ (orders\_api)} + 5 \text{ (orders\_workers)} = 50$.
*   **Pool de réserve** : $5$.
*   **Marge de sécurité** (connexions administrateur d'urgence via DBeaver/CLI) : $5$.

Par conséquent, la valeur minimale de `max_connections` dans ton fichier `postgresql.conf` doit être définie à **60** (la valeur par défaut de PostgreSQL de 100 est donc parfaitement adaptée).
