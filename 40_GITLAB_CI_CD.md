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
