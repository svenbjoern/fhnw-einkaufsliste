# Digitale Einkaufsliste

FHNW · Webbasierte Anwendungen · HS2026 · Projektgruppe C

Die Webanwendung verwaltet mehrere lokale Einkaufslisten. Listen und Artikel lassen sich erstellen, anzeigen, bearbeiten und löschen. Der Fortschritt zeigt, wie viele Artikel vollständig gekauft sind. Die Oberfläche bietet einen hellen und einen dunklen Modus.

## Installation und Start

Voraussetzung ist Python 3.11 oder neuer. Führe die Befehle im Repository-Hauptordner aus.

**Windows (PowerShell)**

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

**macOS**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m uvicorn app.main:app --reload
```

- [Anwendung](http://127.0.0.1:8000/)
- [FastAPI-Dokumentation](http://127.0.0.1:8000/docs)

Beim ersten Start legt die App `einkaufsliste.sqlite3` im Repository-Hauptordner an, falls die Datei fehlt. Eine vorhandene SQLite-Datei mit passendem Schema wird weiterverwendet. Ältere, inkompatible Datenbankschemata werden nicht migriert.

## Architektur

| Layer | Wichtigste Dateien | Aufgabe |
| --- | --- | --- |
| Presentation | [index.html](app/static/index.html), [style.css](app/static/style.css), [app.js](app/static/app.js) | Zeigt die Listen und Formulare an und sendet JSON-Anfragen mit `fetch()`. |
| Service | [main.py](app/main.py), [services.py](app/services.py), [schemas.py](app/schemas.py) | Stellt die FastAPI-Routen bereit und prüft das Eingabeformat mit Pydantic. |
| Business | [business.py](app/business.py) | Prüft Geschäftsregeln und berechnet Restmengen, Kaufstatus und Fortschritt. |
| Persistence | [repository.py](app/repository.py), [models.py](app/models.py), [database.py](app/database.py) | Speichert Einkaufslisten und Artikel mit SQLAlchemy in SQLite. |

## Teileinkäufe

Bei einem Artikel mit geplanter Menge erfasst du unter «Teileinkauf erfassen», wie viel du zusätzlich gekauft hast. Wenn von 3 kg Kartoffeln zunächst 2 kg gekauft werden, bleibt 1 kg offen. Die Business-Schicht rechnet mit `float` und rundet die gekaufte Summe und die Restmenge mit `round(..., 3)`. Erst bei erreichter Planmenge zählt der Artikel als vollständig gekauft.

## Tests

**Windows (PowerShell)**

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

**macOS**

```bash
.venv/bin/python -m pytest -q
```

Die API-Tests verwenden temporäre SQLite-Datenbanken.
