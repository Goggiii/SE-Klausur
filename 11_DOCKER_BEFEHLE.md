# 11 – Docker-Befehle

## Images

```bash
docker build -t <IMAGE> .
docker images
docker pull node:24-alpine
docker image rm <IMAGE>
```

## Container

```bash
docker run -d --name <CONTAINER> -p <HOST>:<CONTAINER_PORT> <IMAGE>
docker ps
docker ps -a
docker logs -f <CONTAINER>
docker exec -it <CONTAINER> sh
docker rm -f <CONTAINER>
```

Sicheres Ersetzen eines laufenden Containers:

```bash
docker rm -f exam-app 2>/dev/null || true
docker run -d --name exam-app -p 4200:4200 exam-app
```

## Named Volume

```bash
docker volume create todo-data
docker run -d \
  -p 3000:3000 \
  -v todo-data:/etc/todos \
  todo-app
```

Prüfen:

```bash
docker volume ls
docker volume inspect todo-data
```

## Bind Mount – Quellcode direkt einhängen

```bash
docker run -p 3000:3000 \
  --workdir /app \
  --volume "$(pwd)":/app \
  --volume todo-data:/etc/todos \
  node:24-alpine \
  sh -c "npm install && npm run dev"
```

Unterschied:

```text
Named Volume: Docker verwaltet den Host-Speicherort.
Bind Mount: konkreter Host-Pfad wird eingebunden.
```

## Netzwerk + MariaDB

```bash
docker network create todo-app

docker run -d \
  --name mariadb \
  --network todo-app \
  --network-alias mariadb \
  --volume todo-mariadb-data:/var/lib/mysql \
  --env MARIADB_ROOT_PASSWORD=secret \
  --env MARIADB_DATABASE=todos \
  mariadb:latest
```

App:

```bash
docker run -d \
  --name todo-app \
  --network todo-app \
  --publish 127.0.0.1:4200:3000 \
  --env MYSQL_HOST=mariadb \
  --env MYSQL_USER=root \
  --env MYSQL_PASSWORD=secret \
  --env MYSQL_DB=todos \
  todo-app
```

## MariaDB prüfen

```bash
docker exec -it mariadb mariadb -u root -p
```

```sql
SHOW DATABASES;
USE todos;
SHOW TABLES;
SELECT * FROM todo_items;
quit
```

## IP eines Containers

```bash
docker inspect \
  -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  <CONTAINER>
```

Besser innerhalb eines Docker-Netzwerks: Service-/Aliasnamen statt IP verwenden.
