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
