# 02 – DIN-A4-Handschriftvorlage

Diese Datei ist absichtlich knapp. Übertrage sie **beidseitig per Hand**.

---

# Vorderseite: Befehle und Vorlagen

## Git / GitLab-Flow

```text
git clone URL
cd PROJEKT
git fetch origin
git switch -c BRANCH
git add .
git commit -m "..."
git push -u origin BRANCH

Remote neuer:
git pull --rebase origin BRANCH
Konflikt:
Marker löschen → git add DATEI → git rebase --continue
```

```text
Issue → Create MR + Branch → Branch bearbeiten
→ push → Pipeline grün → MR mergen → Issue/Branch schließen
```

## Dockerfile

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
EXPOSE 4200
CMD ["npm", "start"]
```

## Docker

```text
docker build -t IMAGE .
docker run -d --name CONTAINER -p HOST:APP IMAGE
docker ps
docker logs -f CONTAINER
docker rm -f CONTAINER
docker exec -it CONTAINER sh
docker volume create NAME
docker inspect CONTAINER
```

## Compose

```text
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
docker compose down --volumes
```

## Tests

```text
cat package.json
npm ci
npm test
Tests NICHT ändern → Code an Erwartung anpassen
```

---

# Rückseite: CI/CD und Fehler

## Pipeline

```yaml
stages: [build, test, deploy]

test-job:
  stage: test
  script:
    - npm ci
    - npm test

deploy-job:
  stage: deploy
  script:
    - docker build -t exam-app .
    - docker rm -f exam-app || true
    - docker run -d --name exam-app -p 4200:4200 exam-app
```

## GitLab-Variablen

```text
CI_COMMIT_REF_NAME = Branch/Tag-Name
CI_COMMIT_BRANCH = Branch
CI_SERVER_HOST = GitLab-Host
CI_PROJECT_PATH = Namespace/Projekt
```

## Runner + Docker

```text
sudo gitlab-runner register
sudo systemctl restart gitlab-runner
sudo usermod -aG docker gitlab-runner
sudo -u gitlab-runner docker ps
```

## Häufigste Fehler

```text
fetch first:
git pull --rebase origin BRANCH

Port belegt:
docker rm -f CONTAINER
sudo lsof -i :PORT

403 Push:
Token mit write_repository als CI-Variable

YAML:
Einrückung; Befehle unter script:
docker compose config / CI Lint

tag exists:
neue Version wählen

Docker permission denied:
gitlab-runner zur docker-Gruppe + Dienst restart
```

## Compose-Merker

```text
Service-Namen sind DNS-Namen:
MYSQL_HOST=db
PMA_HOST=database

Port:
"HOST:CONTAINER"

Volume:
name:/Pfad/im/Container
```
