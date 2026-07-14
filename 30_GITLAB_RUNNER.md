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
