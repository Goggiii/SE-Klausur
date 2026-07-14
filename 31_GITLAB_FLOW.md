# 31 – GitLab-Flow

## Verlangter Ablauf

```text
Issue erstellen
→ aus Issue Branch + Merge Request erstellen
→ Branch lokal auschecken
→ Aufgabe bearbeiten
→ commit + push
→ Pipeline prüfen
→ Merge Request mergen
→ Issue schließen und Branch löschen
```

## Remote-Branch lokal holen

```bash
git fetch origin
git switch --track origin/<BRANCH>
```

Alternativ neuen lokalen Branch erstellen:

```bash
git switch -c <BRANCH>
git push -u origin <BRANCH>
```

## Änderungen

```bash
git add .
git commit -m "Complete <Aufgabe>"
git push
```

## Vor Merge

```bash
git status
git log --oneline -5
```

In GitLab:

- Pipeline grün
- Merge Request mergen
- Source Branch löschen
- Issue geschlossen

## Initial nur `production`

In der Probeklausur ist `production` der Default-Branch. Feature-Branches daher von `production` erzeugen, nicht von `main`.

## Warum GitLab-Flow?

- jede Aufgabe ist über ein Issue nachvollziehbar
- Änderungen werden isoliert auf Feature-Branches entwickelt
- Pipeline prüft vor dem Merge
- Default-/Produktionsbranch bleibt stabil
