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
