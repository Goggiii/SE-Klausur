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
