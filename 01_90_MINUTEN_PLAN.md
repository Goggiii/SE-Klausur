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
