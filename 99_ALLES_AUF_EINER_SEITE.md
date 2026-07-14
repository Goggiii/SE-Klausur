# 99 – Alles auf einer Seite

> Nutze `Strg + F`.



---

# 00 – Start Here

## Klausur gerade gestartet?

➡️ [`01_90_MINUTEN_PLAN.md`](01_90_MINUTEN_PLAN.md)

## Aufgabe enthält …

| Suchwort aus Aufgabe | Öffnen |
|---|---|
| Dockerfile, Basisimage, WORKDIR, EXPOSE, CMD | [`10_DOCKERFILE.md`](10_DOCKERFILE.md) |
| docker build, run, ps, rm, volume, logs | [`11_DOCKER_BEFEHLE.md`](11_DOCKER_BEFEHLE.md) |
| Compose, services, MediaWiki, MySQL, MariaDB | [`20_DOCKER_COMPOSE.md`](20_DOCKER_COMPOSE.md) |
| Runner, register, executor, Docker-Rechte | [`30_GITLAB_RUNNER.md`](30_GITLAB_RUNNER.md) |
| Issue, Branch, Merge Request, GitLab-Flow | [`31_GITLAB_FLOW.md`](31_GITLAB_FLOW.md) |
| stages, jobs, artifacts, rules, variables | [`40_GITLAB_CI_CD.md`](40_GITLAB_CI_CD.md) |
| npm ci, Jest, Tests, Coverage, Code ändern | [`41_TESTS_NODE_JEST.md`](41_TESTS_NODE_JEST.md) |
| production, Tag, Render, Deploy Hook | [`50_DEPLOYMENT.md`](50_DEPLOYMENT.md) |
| 403, fetch first, YAML, Runner, Port belegt | [`60_FEHLERBEHEBUNG.md`](60_FEHLERBEHEBUNG.md) |
| Probeklausur | [`70_PROBEKLAUSUR_CHECKLISTE.md`](70_PROBEKLAUSUR_CHECKLISTE.md) |
| Praktikum I–V | [`80_PRAKTIKA_1_BIS_5.md`](80_PRAKTIKA_1_BIS_5.md) |
| Alles mit Strg+F | [`99_ALLES_AUF_EINER_SEITE.md`](99_ALLES_AUF_EINER_SEITE.md) |

## Direkt kopierbare Vorlagen

| Vorlage | Datei |
|---|---|
| Node-Dockerfile | [`templates/Dockerfile.node`](templates/Dockerfile.node) |
| ToDo + MariaDB | [`templates/compose_todo.yaml`](templates/compose_todo.yaml) |
| MediaWiki + MySQL + phpMyAdmin | [`templates/compose_mediawiki.yaml`](templates/compose_mediawiki.yaml) |
| Traefik + zwei Nginx-Umgebungen | [`templates/compose_traefik.yaml`](templates/compose_traefik.yaml) |
| Praktikum III Endpipeline | [`templates/gitlab_ci_praktikum3.yml`](templates/gitlab_ci_praktikum3.yml) |
| Praktikum IV Endpipeline | [`templates/gitlab_ci_praktikum4.yml`](templates/gitlab_ci_praktikum4.yml) |
| Praktikum V Endpipeline | [`templates/gitlab_ci_praktikum5.yml`](templates/gitlab_ci_praktikum5.yml) |
| Generische Klausur-Pipeline | [`templates/gitlab_ci_exam_shell.yml`](templates/gitlab_ci_exam_shell.yml) |


---

# 01 – 90-Minuten-Plan

## Ziel

Nicht alles nacheinander perfektionieren. Zuerst **funktionierende Minimalstände**, danach verbessern.

## Minute 0–10: Projekt und Runner

```bash
git clone <URL>
cd <PROJEKT>
git status
cat package.json
find . -maxdepth 2 -type f | sort
```

Prüfe sofort:

- Welche Scripts stehen in `package.json`?
- Welcher Port steht im Code?
- Welche Tests schlagen fehl?
- Welche Dateien sind bereits vorbereitet?

Runner registrieren und prüfen:

```bash
sudo gitlab-runner register
sudo systemctl restart gitlab-runner
sudo systemctl status gitlab-runner
```

Bei Docker-Befehlen im CI-Job:

```bash
sudo usermod -aG docker gitlab-runner
sudo systemctl restart gitlab-runner
sudo -u gitlab-runner docker ps
```

## Minute 10–30: Aufgabe 1 vollständig testen

Beispiel Dockerfile:

```bash
docker build -t exam-app .
docker rm -f exam-app 2>/dev/null || true
docker run -d --name exam-app -p 4200:4200 exam-app
curl http://127.0.0.1:4200/api
```

Erst nach lokalem Erfolg committen:

```bash
git add .
git commit -m "Complete Dockerfile"
git push
```

## Minute 30–55: Tests und Pipeline

Tests zuerst lokal:

```bash
npm ci
npm test
```

Tests nicht verändern. Anwendung anhand des erwarteten Werts korrigieren.

Pipeline:

```yaml
test-job:
  stage: test
  script:
    - npm ci
    - npm test
```

Deploy-Befehle lokal testen, bevor sie in YAML kommen.

## Minute 55–80: Docker Compose

```bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f
```

`docker compose config` findet YAML- und Strukturfehler, bevor Container gestartet werden.

## Minute 80–90: Endkontrolle

```bash
git status
docker ps
docker compose ps
```

Prüfen:

- letzte Pipeline grün?
- Browser-Endpunkte erreichbar?
- alle Änderungen committed und gepusht?
- Merge Request erstellt/gemerged?
- keine Tokens im Repository?


---

# 10 – Dockerfile

**Suchwörter:** Dockerfile, Basisimage, LTS, WORKDIR, COPY, RUN, EXPOSE, CMD

## Erst `package.json` lesen

```bash
cat package.json
```

Entscheidend:

- Start-Script, z. B. `"start": "node startServer.js"`
- verwendeter Port im Code
- vorhandene `package-lock.json`

## Robuste Node-Vorlage

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY . .

EXPOSE 4200

CMD ["npm", "start"]
```

### Warum diese Reihenfolge?

1. `package*.json` zuerst: Dependency-Layer bleibt im Cache, solange Pakete unverändert sind.
2. `npm ci`: saubere, reproduzierbare Installation aus `package-lock.json`.
3. Quellcode danach kopieren: Codeänderungen installieren nicht jedes Mal alle Pakete neu.
4. `EXPOSE`: dokumentiert den Container-Port; veröffentlicht ihn nicht automatisch.
5. `CMD`: Standardkommando beim Containerstart.

## Falls keine `package-lock.json` existiert

```dockerfile
RUN npm install --omit=dev
```

## Professor-Vorlage aus Praktikum I

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY . .
RUN npm install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```

## Bauen und testen

```bash
docker build -t exam-app .
docker rm -f exam-app 2>/dev/null || true
docker run -d --name exam-app -p 4200:4200 exam-app
docker logs -f exam-app
```

Im Browser oder Terminal:

```bash
curl http://127.0.0.1:4200/api
```

## Port-Merker

```text
-p HOSTPORT:CONTAINERPORT
```

Beispiel:

```bash
docker run -p 8080:4200 exam-app
```

Aufruf: `http://127.0.0.1:8080`


---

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


---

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


---

# 30 – GitLab Runner

## Für die Klausur empfohlen

Wenn CI-Jobs direkt Docker-Befehle auf dem Prüfungsrechner ausführen sollen:

```text
Shell-Executor
```

Damit laufen `docker build`, `docker rm` und `docker run` direkt auf dem Host.

## Registrieren

Token/URL aus:

```text
Settings → CI/CD → Runners
```

```bash
sudo gitlab-runner register
```

Eingaben:

```text
GitLab URL: aus UI
Token: aus UI
Executor: shell
```

## System-Runner starten

```bash
sudo systemctl restart gitlab-runner
sudo systemctl status gitlab-runner
```

Nicht parallel unnötig starten:

```bash
gitlab-runner run
```

Dieser Befehl startet häufig den User-Mode mit einer anderen `config.toml`.

## Docker-Rechte

```bash
sudo usermod -aG docker gitlab-runner
sudo systemctl restart gitlab-runner
sudo -u gitlab-runner docker ps
```

Falls `docker ps` als `gitlab-runner` funktioniert, kann die Pipeline Docker benutzen.

## Konfigurationen

```text
System-Mode: /etc/gitlab-runner/config.toml
User-Mode:   ~/.gitlab-runner/config.toml
```

## Runner prüfen

```bash
sudo gitlab-runner verify
sudo gitlab-runner list
```

## Docker-Executor

Nur verwenden, wenn die Aufgabe ihn verlangt oder die Docker-Socket-Konfiguration sicher steht. Für Docker-in-CI wäre zusätzlich Docker CLI bzw. Socket-Mount nötig. Der Shell-Executor ist für die Probeklausur einfacher.


---

# 31 – GitLab-Flow

## Verlangter Ablauf

```text
Issue erstellen
→ aus Issue Branch + Merge Request erstellen
→ Branch lokal auschecken
→ Aufgabe bearbeiten
→ commit + push
→ Pipeline prüfen
→ Merge Request mergen
→ Issue schließen und Branch löschen
```

## Remote-Branch lokal holen

```bash
git fetch origin
git switch --track origin/<BRANCH>
```

Alternativ neuen lokalen Branch erstellen:

```bash
git switch -c <BRANCH>
git push -u origin <BRANCH>
```

## Änderungen

```bash
git add .
git commit -m "Complete <Aufgabe>"
git push
```

## Vor Merge

```bash
git status
git log --oneline -5
```

In GitLab:

- Pipeline grün
- Merge Request mergen
- Source Branch löschen
- Issue geschlossen

## Initial nur `production`

In der Probeklausur ist `production` der Default-Branch. Feature-Branches daher von `production` erzeugen, nicht von `main`.

## Warum GitLab-Flow?

- jede Aufgabe ist über ein Issue nachvollziehbar
- Änderungen werden isoliert auf Feature-Branches entwickelt
- Pipeline prüft vor dem Merge
- Default-/Produktionsbranch bleibt stabil


---

# 40 – GitLab CI/CD

## Grundstruktur

```yaml
stages:
  - build
  - test
  - deploy

build-job:
  stage: build
  script:
    - echo "Build"

test-job:
  stage: test
  script:
    - npm ci
    - npm test

deploy-job:
  stage: deploy
  script:
    - echo "Deploy"
```

## Begriffe

```text
Pipeline = gesamter Ablauf
Stage = Phase, z. B. test
Job = konkrete Arbeit innerhalb einer Stage
script = auszuführende Shell-Befehle
Runner = Rechner/Prozess, der Jobs ausführt
```

## Artifacts zwischen Stages

```yaml
build-job:
  stage: build
  script:
    - echo "Hello from $CI_COMMIT_REF_NAME!" > output.txt
  artifacts:
    paths:
      - output.txt

deploy-job:
  stage: deploy
  script:
    - cat output.txt
```

Ohne Artifact ist eine erzeugte Datei im nächsten Job nicht zuverlässig vorhanden.

## Wichtige Variablen

```text
$CI_COMMIT_REF_NAME   Branch- oder Tag-Name
$CI_COMMIT_BRANCH     Branch-Name bei Branch-Pipeline
$CI_JOB_NAME          Jobname
$CI_SERVER_HOST       GitLab-Host
$CI_PROJECT_PATH      Namespace/Projekt
$GITLAB_USER_EMAIL    E-Mail des auslösenden Benutzers
$GITLAB_USER_NAME     Name des auslösenden Benutzers
```

## Rules

Nur auf `production`:

```yaml
rules:
  - if: '$CI_COMMIT_BRANCH == "production"'
```

Nicht auf `production`:

```yaml
rules:
  - if: '$CI_COMMIT_BRANCH != "production"'
```

Manueller Job außer auf `main`/`production`:

```yaml
rules:
  - if: '$CI_COMMIT_REF_NAME == "main" || $CI_COMMIT_REF_NAME == "production"'
    when: never
  - when: manual
```

## Pipeline-Duplikate bei Merge Requests verhindern

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH && $CI_OPEN_MERGE_REQUESTS
      when: never
    - if: $CI_COMMIT_BRANCH
```

## CI-Variable / Geheimnis

Unter:

```text
Settings → CI/CD → Variables
```

Nie Token direkt in YAML schreiben.

## Automatischer Push aus CI

```bash
git push \
  "https://gitlab-ci-token:$PROJECT_ACCESS_TOKEN@$CI_SERVER_HOST/$CI_PROJECT_PATH.git" \
  HEAD:$CI_COMMIT_REF_NAME
```

Token benötigt `write_repository`.

## YAML prüfen

- GitLab CI Lint / Pipeline Editor → Validate
- Einrückung mit Leerzeichen
- jeder Befehl unter `script:` eingerückt


---

# 41 – Node, npm, Jest und Tests

## Immer zuerst

```bash
cat package.json
```

Scripts bestimmen die Befehle:

```json
"scripts": {
  "test": "jest",
  "start": "node startServer.js",
  "build": "tsc"
}
```

## Saubere Installation

```bash
npm ci
```

Voraussetzung: `package-lock.json`.

Kurzform aus Praktikum IV:

```bash
npm clean-install-test
```

Dies führt eine saubere Installation und anschließend Tests aus.

## Tests lokal

```bash
npm ci
npm test
```

## Test schlägt fehl

Regel:

```text
Tests nicht ändern.
Erwartung im Test lesen.
Anwendung so ändern, dass sie die Erwartung erfüllt.
```

Beispiel aus der Probeklausur:

Test erwartet:

```js
'Willkommen auf unserer Homepage!'
```

Anwendung liefert einen anderen Text. Nur die Anwendung korrigieren.

## TypeScript-Build

```bash
npm run build
npm start
```

## Coverage in GitLab

Professor-Lösung:

```yaml
coverage: /All\sfiles.*?\s+(\d+.\d+)/
```

Robuster für ganze Zahlen:

```yaml
coverage: /All\sfiles.*?\s+(\d+(?:\.\d+)?)/
```

## Prettier / Lint

Script aus `package.json`:

```bash
npm run lint:fix
```

Änderungen erkennen:

```bash
git status --porcelain
```

Professor-Muster:

```bash
CHANGES=$(git status --porcelain | wc -l)
if [ "$CHANGES" != "0" ]; then
  git config --global user.email "${GIT_USER_EMAIL:-$GITLAB_USER_EMAIL}"
  git config --global user.name "${GIT_USER_NAME:-$GITLAB_USER_NAME}"
  git commit -a -m "${CI_JOB_NAME}"
  git push "https://gitlab-ci-token:$PROJECT_ACCESS_TOKEN@$CI_SERVER_HOST/$CI_PROJECT_PATH.git" HEAD:$CI_COMMIT_REF_NAME
  exit 1
fi
```

`exit 1` stoppt den ersten Lauf. Der Push startet einen zweiten Lauf mit bereits formatiertem Code.


---

# 50 – Deployment, Production und Tags

## Docker-Deployment im CI-Job

```yaml
deploy-job:
  stage: deploy
  script:
    - docker build -t exam-app .
    - docker rm -f exam-app 2>/dev/null || true
    - docker run -d --name exam-app -p 4200:4200 exam-app
```

Warum `|| true`?

Der erste Lauf darf nicht fehlschlagen, nur weil noch kein alter Container existiert.

## Manueller Merge nach `production`

Professor-Muster aus Praktikum V:

```yaml
Merge manually into production:
  stage: commitChanges
  rules:
    - if: '$CI_COMMIT_REF_NAME == "main" || $CI_COMMIT_REF_NAME == "production"'
      when: never
    - when: manual
  allow_failure: false
  script:
    - git config --global user.email "${GIT_USER_EMAIL:-$GITLAB_USER_EMAIL}"
    - git config --global user.name "${GIT_USER_NAME:-$GITLAB_USER_NAME}"
    - git stash --all
    - git checkout origin/production
    - git merge --no-ff -m "Merge '$CI_COMMIT_REF_NAME' into 'production'" origin/$CI_COMMIT_REF_NAME
    - git tag -a v$MAJOR.$MINOR.$PATCH -m "version $MAJOR.$MINOR.$PATCH"
    - git push "https://gitlab-ci-token:$PROJECT_ACCESS_TOKEN@$CI_SERVER_HOST/$CI_PROJECT_PATH.git" --tags -o ci.skip
    - git push "https://gitlab-ci-token:$PROJECT_ACCESS_TOKEN@$CI_SERVER_HOST/$CI_PROJECT_PATH.git" HEAD:production
```

Wichtig:

```text
Tag-Push: ci.skip
Production-Push: NICHT ci.skip
```

Der Production-Push muss eine neue Pipeline auslösen, damit die Deploy-Stage läuft.

## Semantic Versioning

```text
vMAJOR.MINOR.PATCH
v1.2.3
```

- MAJOR: inkompatible/größere Änderung
- MINOR: neue Funktion
- PATCH: Fehlerkorrektur

## Render

Einstellungen:

```text
Branch: production
Region: Frankfurt (EU Central)
Build: npm install && npm run build
Start: npm start
Auto-Deploy: Off
```

Deploy-Key als maskierte CI/CD-Variable:

```text
DEPLOY_KEY
```

Job:

```yaml
Deploy:
  stage: deploy
  rules:
    - if: '$CI_COMMIT_REF_NAME == "production"'
      when: always
    - when: never
  script:
    - curl -s -o /dev/null "https://api.render.com/deploy/<SERVICE_ID>?key=${DEPLOY_KEY}"
  environment:
    name: production
    url: https://<PUBLIC-SERVICE-URL>
```

## Shallow Clone

Bei Merge-/History-Problemen:

```text
Settings → CI/CD → General pipelines → Git shallow clone = 0
```


---

# 60 – Fehlerbehebung

## `fetch first` / non-fast-forward

```bash
git pull --rebase origin <BRANCH>
git push origin <BRANCH>
```

## Rebase-Konflikt

Datei enthält:

```text
<<<<<<<
=======
>>>>>>>
```

Gewünschten Inhalt behalten, Marker entfernen:

```bash
git add <DATEI>
git rebase --continue
```

Abbrechen:

```bash
git rebase --abort
```

## YAML ungültig

Prüfen:

```bash
sed -n '1,160l' .gitlab-ci.yml
```

Häufig:

- falsche Einrückung
- `- git ...` außerhalb von `script:`
- Tabs
- fehlender Doppelpunkt

## Docker-Port belegt

```bash
docker ps
docker rm -f <ALTER_CONTAINER>
sudo lsof -i :<PORT>
```

## `permission denied` bei Docker im Runner

```bash
sudo usermod -aG docker gitlab-runner
sudo systemctl restart gitlab-runner
sudo -u gitlab-runner docker ps
```

## Runner 403 / unhealthy

- alten User-Mode nicht manuell starten
- Systemdienst verwenden
- Runner in GitLab prüfen oder neu registrieren

```bash
sudo gitlab-runner list
sudo gitlab-runner verify
sudo systemctl restart gitlab-runner
```

## Docker Image Pull schlägt fehl

```bash
docker pull node:24-alpine
sudo systemctl restart docker
sudo systemctl restart gitlab-runner
```

Danach Job erneut starten.

## CI-Push 403

Ursache: Job hat keine Schreibrechte.

- Project Access Token
- Scope `write_repository`
- als CI/CD-Variable speichern
- Branch-Schutz/Rolle prüfen

## `tag already exists`

Neue Versionsnummer wählen:

```text
v0.0.1 → v0.0.2
```

## Compose startet nicht

```bash
docker compose config
docker compose ps
docker compose logs -f
```

## Service kann Datenbank nicht erreichen

Nicht `localhost` verwenden. Service-Name benutzen:

```text
MYSQL_HOST=db
PMA_HOST=database
```

## `npm ci` schlägt fehl

Prüfen:

- existiert `package-lock.json`?
- passen `package.json` und Lock-Datei zusammen?

Falls keine Lock-Datei:

```bash
npm install
```


---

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


---

# 80 – Praktika I bis V

## Praktikum I

- Docker installieren
- Dockerfile erstellen
- Image bauen und Container starten
- Container ersetzen
- Named Volume für SQLite
- Bind Mount für Quellcode
- Nodemon

Kernbefehle:

```bash
docker build -t todo-app .
docker run -p 3000:3000 todo-app
docker rm -f <ID>
docker volume create todo-db
docker run -p 3000:3000 -v todo-db:/etc/todos todo-app
```

## Praktikum II

- eigenes Docker-Netzwerk
- MariaDB-Container
- App über Umgebungsvariablen verbinden
- Compose mit App, DB und Volume

Kernidee:

```text
Container sprechen über Service-/Aliasnamen.
Persistenz über /var/lib/mysql.
```

## Praktikum III

- GitLab-Runner mit Shell-Executor
- GitLab-Flow
- Build/Deploy-Stages
- Artifacts
- Nginx-Deployment
- Traefik + dev/production
- GitLab Environments
- `rules` und `workflow`
- Test-Stage mit `html-validate`

Endvorlage: `templates/gitlab_ci_praktikum3.yml`

## Praktikum IV

- gitlab.com Projekt importieren
- eigener Runner, Shared Runner deaktivieren
- Prettier-Lint
- CI-Commit und Push mit Token
- absichtliches `exit 1`
- Tests und Coverage
- TDD: Route anhand bestehender Tests ergänzen

Endvorlage: `templates/gitlab_ci_praktikum4.yml`

## Praktikum V

- manuelles Merge nach `production`
- Semantic-Version-Tag
- Tag-Push mit `ci.skip`
- Production-Push löst Deploy-Pipeline aus
- Render Web Service
- Auto-Deploy aus
- Deploy Hook
- GitLab Environment

Endvorlage: `templates/gitlab_ci_praktikum5.yml`
