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
