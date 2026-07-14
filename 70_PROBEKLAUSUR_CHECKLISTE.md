# 70 – Probeklausur-Checkliste

Die Probeklausur kombiniert Praktikum I–V.

## Ausgangslage

- Default-Branch: `production`
- Node-App mit `package.json`
- leeres `Dockerfile`
- unvollständige `.gitlab-ci.yml`
- unvollständige `docker-compose.yml`
- Tests enthalten bewusst eine Abweichung zur Anwendung

## Aufgabe 1 – Dockerfile

Vor Bearbeitung:

```bash
cat package.json
cat startServer.js
```

Prüfen:

```text
Node LTS
WORKDIR
Dependencies als eigener Layer
Anwendung kopieren
CMD aus package.json
EXPOSE 4200
```

Test:

```bash
docker build -t exam-app .
docker rm -f exam-app 2>/dev/null || true
docker run -d --name exam-app -p 4200:4200 exam-app
curl http://127.0.0.1:4200/api
```

## Aufgabe 2 – Test

```bash
npm ci
npm test
```

Die Tests erwarten auf `/`:

```text
Willkommen auf unserer Homepage!
```

Tests nicht ändern, Anwendung korrigieren.

Pipeline-Test:

```yaml
test-job:
  stage: test
  script:
    - npm ci
    - npm test
```

Deploy:

```yaml
deploy-job:
  stage: deploy
  script:
    - docker build -t exam-app .
    - docker rm -f exam-app 2>/dev/null || true
    - docker run -d --name exam-app -p 4200:4200 exam-app
```

## Aufgabe 3 – Compose

Nutze [`templates/compose_mediawiki.yaml`](templates/compose_mediawiki.yaml).

Kontrolle:

```text
MediaWiki 8080:80
phpMyAdmin 3000:80
database-Service heißt database
PMA_HOST=database
DB-Volume → /var/lib/mysql
Bilder-Volume → /var/www/html/images
restart: always für alle
```

Ersteinrichtung:

1. `docker compose up -d`
2. `http://127.0.0.1:8080`
3. Datenbankhost `database`
4. `LocalSettings.php` ins Projekt
5. Mount aktivieren
6. Services neu starten
7. neue Wiki-Seite anlegen
8. über `http://127.0.0.1:3000` in phpMyAdmin prüfen
