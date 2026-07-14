# Upload zu GitLab

## Variante A – neues Repository lokal befüllen

```bash
git clone <DEIN-CHEATSHEET-REPO>
cd <REPO>
```

Den Inhalt dieses Ordners hinein kopieren, danach:

```bash
git add .
git commit -m "Add SE exam cheatsheet"
git push
```

## Variante B – GitLab Weboberfläche

Mehrere Dateien lassen sich am einfachsten als Repository über Git lokal hochladen. Einzelne spätere Änderungen kannst du direkt im GitLab Web IDE vornehmen.

## Vor der Prüfung prüfen

- Repository ist über den Hochschulrechner erreichbar.
- `00_START_HERE.md` öffnet sich.
- Links funktionieren.
- `99_ALLES_AUF_EINER_SEITE.md` lässt sich mit `Strg + F` durchsuchen.
- Keine echten Tokens oder Passwörter gespeichert.
