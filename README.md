# Docker WordPress — Local Development

Lightweight, reproducible local WordPress development environment using Docker (docker-compose).

## Overview
This repository provides a ready-to-run local WordPress environment with:
- Wordpress 
- MariaDB
- phpMyAdmin 
- Persistent volumes for code and database

## Requirements
- Docker (>= 20.x) and Docker Compose (v2 recommended)
- Git (optional)

## Quick start
1. Clone or create project directory.
2. Create a `.env` (see example below).
3. Start services:
    ```
    docker compose up -d
    ```
4. Visit:
    - WordPress: http://localhost:8080
    - phpMyAdmin: http://localhost:8081

To stop and remove containers (keep volumes):
```
docker compose down
```

To remove containers and volumes:
```
docker compose down -v
```

## Example .env
```
MYSQL_DATABASE=wp_database
MYSQL_USER=wp_user
MYSQL_PASSWORD=wp_password
MYSQL_ROOT_PASSWORD=root_password
```

## License
GPL v2 or later

That's it — start coding.