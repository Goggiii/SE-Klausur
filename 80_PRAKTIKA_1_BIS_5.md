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
