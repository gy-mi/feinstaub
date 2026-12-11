# server/ – Flask-Server mit MySQL und Karten-Website

Nimmt die Messdaten der App per HTTPS an (Token pro Messgerät), speichert sie in MySQL und zeigt
sie öffentlich auf einer Leaflet-Karte. Region (Kartenausschnitt) und Zeitfenster sind wählbar.
Upload-Format: siehe Root-CLAUDE.md.

## Stack

- Python ≥ 3.11, Flask 3 (App-Factory, Blueprints `api` und `web`)
- SQLAlchemy 2 mit Flask-SQLAlchemy, Migrationen mit Alembic über Flask-Migrate, Treiber PyMySQL
- MySQL 8.4 LTS, Zeichensatz `utf8mb4`
- Gunicorn als WSGI-Server hinter Nginx (TLS, statische Dateien, Rate-Limit), Betrieb per systemd
- Frontend: statisches HTML/CSS/JavaScript (ES-Module) mit Leaflet, ohne Build-Schritt.
  Leaflet liegt lokal unter `static/vendor/`, keine CDNs.
- Tests mit pytest, Lint und Format mit ruff

## Befehle

```sh
cd server
python -m venv .venv && . .venv/bin/activate
pip install -e ".[dev]"
flask --app feinstaub_server db upgrade                    # Migrationen anwenden
flask --app feinstaub_server run --debug                   # Entwicklungsserver
flask --app feinstaub_server device add FS-A1B2C3 --name Rad   # Gerät anlegen, Token wird einmal angezeigt
pytest
ruff check . && ruff format --check .
```

## Struktur

```
server/
├── feinstaub_server/
│   ├── __init__.py      # create_app()
│   ├── config.py        # Konfiguration aus Umgebungsvariablen
│   ├── models.py        # Device, Measurement
│   ├── api/             # /api/v1/… (Upload, Abfrage)
│   ├── web/             # Kartenseite, Impressum, Datenschutz
│   ├── cli.py           # flask device add|list|revoke
│   ├── static/          # JS, CSS, vendor/leaflet
│   └── templates/
├── migrations/          # Alembic
├── deploy/              # Vorlagen: nginx.conf, gunicorn.service
├── tests/
└── pyproject.toml
```

## Konfiguration

Nur über Umgebungsvariablen (lokal `.env`, nie committen; `.env.example` aktuell halten):
`DATABASE_URL` (`mysql+pymysql://…?charset=utf8mb4`), `SECRET_KEY`, `MAX_POINTS` (Standard 5000),
`MAX_RANGE_DAYS` (Standard 31).

## Datenbank

- Zeiten als `DATETIME(3)` in UTC; jede Verbindung mit `time_zone = '+00:00'`. Kein `TIMESTAMP`
  (Zeitzonenumrechnung, Grenze im Jahr 2038).
- `measurement`: alle Felder aus der Root-API plus `device_id` und `created_at`. `lat`/`lon` als
  `DECIMAL(9,6)`, Messwerte nullable. `UNIQUE (device_id, boot_id, seq)`, Indizes auf
  `measured_at` und `(lat, lon)`.
- `device`: `device_id` (unique), Name, SHA-256-Hash des Tokens (Token = 32 Zufallsbytes, nie im
  Klartext speichern), angelegt am, zuletzt gesehen.
- Upload in einer Transaktion pro Batch: vorhandene Schlüssel des Batches per SELECT ermitteln,
  nur neue einfügen, `accepted`/`duplicates` zählen. Der UNIQUE-Index sichert zusätzlich ab
  (`ON DUPLICATE KEY UPDATE id = id`). Kein `INSERT IGNORE`, das verschluckt auch andere Fehler.
- Schemaänderungen nur über Alembic-Migrationen.
- Rohwerte nie ändern. Abgeleitete Werte (z. B. feuchtekorrigiertes PM) in eigenen Spalten oder
  einer eigenen Tabelle mit Methodenversion.

## API

- `POST /api/v1/measurements` wie in der Root-CLAUDE.md. Das Token muss zu `device_id` passen.
  Höchstens 1000 Datensätze bzw. 2 MB. Streng validieren: Typen, Plausibilitätsgrenzen aus den
  Messbereichen der Datenblätter, `measured_at` höchstens 5 min in der Zukunft.
- `GET /api/v1/measurements?from=…&to=…&bbox=minLon,minLat,maxLon,maxLat&param=pm2_5[&device=…]`,
  öffentlich. `from`/`to` als ISO 8601 UTC, Zeitraum ≤ `MAX_RANGE_DAYS`. Liefert bis `MAX_POINTS`
  Einzelpunkte, darüber serverseitig auf ein Raster aggregiert (Mittelwert und Anzahl je Zelle,
  Zellgröße aus der bbox). Antwort enthält `"mode": "points"` oder `"mode": "grid"`.
- `GET /api/v1/devices`, öffentlich: `device_id`, Name, erste und letzte Messung.
- Fehler immer als JSON: `{"error": "…", "details": […]}`.

## Website

- Eine Seite mit Karte (Leaflet, OSM-Kacheln), Zeitfenster (Von/Bis in Browser-Lokalzeit, dazu
  Schnellwahl 1 h, heute, 7 Tage), Messgröße (PM1, PM2.5, PM4, PM10, Temperatur, Feuchte, Druck)
  und Gerät.
- Region = aktueller Kartenausschnitt; nach Verschieben oder Zoomen verzögert (debounced) neu laden.
- Punkte nach Messwert eingefärbt, mit Legende; Popup mit allen Werten und Lokalzeit.
  Raster-Antworten als Rechtecke.
- Zeiten: Eingaben in Lokalzeit → als UTC (ISO 8601 mit `Z`) an die API; Anzeige mit
  `Intl.DateTimeFormat` in Lokalzeit. Druck in hPa anzeigen, gespeichert bleibt Pa.
- Farbskala und Schwellenwerte nur aus belegter Quelle (offener Punkt, siehe Root-CLAUDE.md);
  Quelle in Legende und Code nennen.
- Bewusst öffentlich ohne Login. Seiten für Impressum und Datenschutzerklärung vorsehen, die Texte
  liefert der Betreiber.
- OSM-Tile-Usage-Policy einhalten: Attribution sichtbar, kein Vorabladen oder Massenabruf
  (https://operations.osmfoundation.org/policies/tiles/).

## Deployment

- Nginx: TLS mit Let's Encrypt, `/static/` direkt ausliefern, Proxy auf Gunicorn über Unix-Socket,
  `client_max_body_size 2m`, `limit_req` für `/api/`. Zugriffslogs mit gekürzten IP-Adressen
  oder kurzer Aufbewahrung.
- Gunicorn als systemd-Service (`deploy/gunicorn.service`), Worker-Anzahl konfigurierbar.
- Zielserver und Domain sind noch offen: Vorlagen parametrisieren, keine Hostnamen oder Pfade erfinden.

## Tests

- pytest gegen eine echte MySQL-Testdatenbank, nicht SQLite (`DATETIME(3)`, Zeitzonen und
  `ON DUPLICATE KEY` verhalten sich dort anders). Eine Fixture legt das Schema per Migration an.
- Pflichttests: gleicher Batch zweimal → keine Duplikate; Token passt nicht zu `device_id` → 401;
  Zeitzonen (Eingabe mit `Z`, DB in UTC); Filter nach bbox und Zeit; Rasteraggregation ab `MAX_POINTS`;
  Beispiel-JSON aus der Root-CLAUDE.md wird angenommen.
