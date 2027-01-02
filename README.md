# :whale2: Everything Dockerized

Everything Dockerized

> [!IMPORTANT]
> This repository contains templates on how to setup different Docker services
> and should not be taken as a complete and production grade configuration.


## Contents

- [Contents](#contents)
  - [Dependencies](#dependencies)
  - [Services](#services)
  - [Configuration](#configuration)
  - [Connecting to Services](#connecting-to-services)
- [License](#license)


### Dependencies

- [Docker](https://www.docker.com/)
- [DBeaver](https://dbeaver.io/) - I recommend using DBeaver as it is the most easy to use and accessible database interface.
  - [Linux](https://flathub.org/apps/io.dbeaver.DBeaverCommunity)


### Services

| Category       | Name      | Command                           | Port(s)                     | Description                            |
|----------------|-----------|-----------------------------------|-----------------------------|----------------------------------------|
| AI / LLMs      | Ollama    | `docker compose up -d ollama`     | `11434`                     | Local LLM runner (Vulkan / `/dev/dri`) |
| AI / LLMs      | OpenWebUI | `docker compose up -d openwebui`  | `3000`                      | Web UI for Ollama                      |
| Auth           | Keycloak  | `docker compose up -d keycloak`   | `8080`                      | Identity and access management         |
| Databases      | MySQL     | `docker compose up -d mysql`      | `3306`                      | MySQL                                  |
| Databases      | Postgres  | `docker compose up -d postgres`   | `5432`                      | PostgreSQL                             |
| Databases      | Redis     | `docker compose up -d redis`      | `6379`                      | In-memory data store                   |
| Messaging      | Kafka     | `docker compose up -d kafka`      | `9092`                      | Event streaming platform (KRaft)       |
| Messaging      | RabbitMQ  | `docker compose up -d rabbitmq`   | `5672`, `15672`             | Message broker + management UI         |
| Virtualization | Proxmox   | `docker compose up -d proxmox`    | `8006`, `${SSH_PORT:-2222}` | Proxmox VE inside Docker               |
| Web Apps       | WordPress | `docker compose up -d wordpress`  | `8081`                      | WordPress                              |


### Configuration

Create a copy of `.env.example` named `.env`, then open the `.env` and set the
required environment variables.


### Connecting to Services

```bash
# Default Postgres port is 5432
docker exec -it dockerized.postgres psql -U <USERNAME> <DB_NAME>

# Default MySQL port is 3306
docker exec -it dockerized.mysql mysql -u <USERNAME> -p

# Default Redis port is 6379
docker exec -it dockerized.redis redis-cli -a <REDIS_PASSWORD>

# Web UIs
open http://localhost:3000    # OpenWebUI
open http://localhost:8080    # Keycloak
open http://localhost:15672   # RabbitMQ Management
open https://localhost:8006   # Proxmox VE
```


### License

This project is provided under the [MIT License](./LICENSE).
