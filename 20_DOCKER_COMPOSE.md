# 20 – Docker Compose

**Suchwörter:** compose, services, environment, volumes, ports, depends_on, MediaWiki

## Übersetzung `docker run` → Compose

| `docker run` | Compose |
|---|---|
| Image | `image:` |
| Startbefehl | `command:` |
| `-p` | `ports:` |
| `-v` | `volumes:` |
| `-e` | `environment:` |
| `--workdir` | `working_dir:` |
| `--name` | `container_name:` |
| Neustart | `restart: always` |

## Grundbefehle

```bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
docker compose down --volumes
```

`docker compose config` immer zuerst benutzen.

## ToDo + MariaDB

Siehe [`templates/compose_todo.yaml`](templates/compose_todo.yaml).

Wichtig:

```yaml
MYSQL_HOST: db
```

`db` ist der Service-Name und wird im Compose-Netzwerk automatisch als Hostname aufgelöst.

## MediaWiki + MySQL + phpMyAdmin

Siehe [`templates/compose_mediawiki.yaml`](templates/compose_mediawiki.yaml).

Prüfungsmerker:

```text
MediaWiki: Host-Port 8080 → Container-Port 80
phpMyAdmin: Host-Port 3000 → Container-Port 80
DB-Hostname in MediaWiki: database
PMA_HOST: database
MySQL-Daten: /var/lib/mysql
MediaWiki-Bilder: /var/www/html/images
alle Services: restart: always
```

## LocalSettings.php richtig einbinden

1. Zuerst Compose ohne Mount der `LocalSettings.php` starten.
2. MediaWiki-Ersteinrichtung durchführen.
3. heruntergeladene `LocalSettings.php` in das Projekt legen.
4. Mount aktivieren:

```yaml
- ./LocalSettings.php:/var/www/html/LocalSettings.php:ro
```

5. neu starten:

```bash
docker compose down
docker compose up -d
```

## Typischer Fehler

Eine nicht vorhandene Datei als Bind Mount kann als Verzeichnis angelegt werden. Darum den Mount erst aktivieren, wenn `LocalSettings.php` wirklich existiert.
