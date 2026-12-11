# Feinstaub-Messstation (Monorepo)

Mobile Feinstaub-Messstation für draußen. Ein ESP32-C5 misst mit SPS30 (Feinstaub) und BME280
(Temperatur, Feuchte, Luftdruck). Eine Android-App empfängt die Daten per Bluetooth LE, ergänzt
GPS-Position und Zeit und lädt sie auf einen Server. Der Server speichert sie in MySQL und zeigt
sie öffentlich auf einer Karte.

```
SPS30 + BME280 --I2C--> ESP32-C5 --BLE--> Android-App --HTTPS/JSON--> Flask-Server --> MySQL + Karte
                        | Serial: CSV-Zeile alle 5 s  | Room-DB (lokal)
                        | LittleFS: CSV-Dateien        | GPS-Track
```

## Unterprojekte

| Ordner | Inhalt |
|---|---|
| `firmware/` | Arduino-Sketch (Arduino-ESP32-Core 4.0.x) für ESP32-C5, Build mit arduino-cli |
| `android-app/` | Kotlin + Jetpack Compose, Foreground Service für BLE und GPS |
| `server/` | Flask + Gunicorn + Nginx + MySQL, öffentliche Leaflet-Karte |

Jedes Unterprojekt hat eine eigene CLAUDE.md. Claude Code lädt sie, sobald es Dateien in diesem
Ordner liest oder bearbeitet; sie ergänzt diese Datei. Die Schnittstellen unten gelten für alle
drei Projekte und werden nur hier geändert.

## Projektweite Regeln

- **Zeit:** Erfassen, übertragen und speichern ausschließlich in UTC. Lokalzeit nur in der Anzeige
  (Zeitzone des Handys bzw. Browsers). JSON und CSV: ISO 8601 mit `Z`, z. B. `2026-12-03T12:20:05Z`.
  BLE: Unix-Sekunden.
- **Rohwerte** nie verändern oder überschreiben. Korrekturen (z. B. Feuchtekorrektur der PM-Werte)
  nur auf dem Server als zusätzliche, versionierte Berechnung.
- **Schlüssel** eines Messwerts ist `(device_id, boot_id, seq)`. App und Server deduplizieren
  darüber, Uploads sind idempotent.
- **Feldnamen und Einheiten** wie in der Tabelle unten, in allen Projekten gleich (Code, CSV, JSON, DB).
- **Schnittstellen ändern** (BLE-Paket, Befehle, HTTP-API): Formatversion erhöhen, Firmware, App und
  Server samt Tests im selben Commit anpassen, diese Datei aktualisieren.
- **Fachliche Werte** (Grenzwerte, Farbskalen, Korrekturformeln) nie erfinden. Nur aus belegter
  Quelle übernehmen und die Quelle im Code verlinken.
- **Nicht raten:** Bei offenen Punkten (unten) oder fehlenden Angaben nachfragen.
- **Sprache:** Doku und UI-Texte Deutsch; Code, Bezeichner, Kommentare und Commit-Messages Englisch.
- **Commits:** klein, mit Präfix `firmware:`, `app:`, `server:` oder `docs:`.
- **Secrets** (Geräte-Tokens, `.env`, Keystores, Passwörter) nie committen.

## Messgrößen

| Feld | Größe | Einheit | BLE-Typ, Auflösung |
|---|---|---|---|
| `pm1_0`, `pm2_5`, `pm4_0`, `pm10` | Massenkonzentration (SPS30) | µg/m³ | uint16, 0.1 |
| `nc0_5`, `nc1_0`, `nc2_5`, `nc4_0`, `nc10` | Anzahlkonzentration (SPS30) | #/cm³ | uint16, 0.1 |
| `typ_size_um` | typische Partikelgröße (SPS30) | µm | uint16, 0.001 |
| `temp_c` | Temperatur (BME280) | °C | int16, 0.01 |
| `rh_pct` | relative Feuchte (BME280) | % | uint16, 0.01 |
| `press_pa` | Luftdruck (BME280) | Pa | uint32, 1 |

Fehlende Werte: BLE `0xFFFF` (uint16), `0x7FFF` (int16), `0xFFFFFFFF` (uint32); CSV leeres Feld;
JSON `null`. Zusätzlich ist immer das passende Fehler-Flag gesetzt.

## Schnittstelle 1: BLE (firmware → android-app)

Der ESP32-C5 kann nur Bluetooth LE, kein klassisches Bluetooth (also kein SPP).

| Element | UUID | Eigenschaft | Inhalt |
|---|---|---|---|
| Service | `e8c50001-12b7-46ab-9b2c-1053aee647c5` | | |
| `live` | `e8c50002-12b7-46ab-9b2c-1053aee647c5` | Notify | Messpaket v1 (binär) |
| `control` | `e8c50003-12b7-46ab-9b2c-1053aee647c5` | Write | ASCII-Befehl, eine Zeile |
| `info` | `e8c50004-12b7-46ab-9b2c-1053aee647c5` | Read | UTF-8-JSON mit Gerätestatus |

- `device_id` = `FS-` + letzte 3 Byte der eFuse-MAC als Hex in Großbuchstaben (`FS-A1B2C3`),
  zugleich BLE-Gerätename.
- Advertising: Service-UUID im Advertising-Paket, Name in der Scan Response (31-Byte-Limit).
- Die App fordert nach dem Verbinden MTU 247 an. Ein Paket muss in eine Notification passen (MTU ≥ 49).

**Messpaket v1:** 46 Byte, Little Endian, ohne Padding.

| Offset | Typ | Feld | Bedeutung |
|---|---|---|---|
| 0 | uint8 | `fmt` | Formatversion = 1 |
| 1 | uint8 | `flags` | siehe unten |
| 2 | uint32 | `boot_id` | Startzähler im NVS; beim allerersten Start zufällig (1 … 2³¹−1), danach +1 je Start |
| 6 | uint32 | `seq` | ab 0 je Start, +1 je Messung |
| 10 | uint32 | `uptime_ms` | ms seit Start am Ende des Messfensters (Überlauf nach ca. 49,7 Tagen) |
| 14 | uint32 | `utc_s` | Unix-Zeit in s am Ende des Messfensters, 0 = Uhr nicht gesetzt |
| 18 | 4 × uint16 | `pm1_0`, `pm2_5`, `pm4_0`, `pm10` | |
| 26 | 5 × uint16 | `nc0_5`, `nc1_0`, `nc2_5`, `nc4_0`, `nc10` | |
| 36 | uint16 | `typ_size_um` | |
| 38 | int16 | `temp_c` | |
| 40 | uint16 | `rh_pct` | |
| 42 | uint32 | `press_pa` | |

`flags`: Bit 0 `TIME_SYNCED` (`utc_s` gültig) · Bit 1 `SPS30_ERROR` · Bit 2 `BME280_ERROR` ·
Bit 3 `SPS30_WARMUP` (erste 30 s nach Messstart) · Bit 4 `SPS30_CLEANING` · Bit 5 `HISTORY`
(nachgesendet) · Bit 6 `STORAGE_ERROR` · Bit 7 reserviert (0).

**Testvektor** (Pflicht in den Tests von Firmware und App):

```
01 01 78 56 34 12 D2 04 00 00 90 25 5E 00 75 5E 11 6B 20 00 29 00 2E 00 31 00
D5 00 FA 00 FE 00 FF 00 FF 00 00 02 A7 FE D6 1F BA 7F 01 00
```

Entspricht: `flags` 1, `boot_id` 305419896, `seq` 1234, `uptime_ms` 6170000, `utc_s` 1796300405
(= 2026-12-03T12:20:05Z), PM 3.2 / 4.1 / 4.6 / 4.9, NC 21.3 / 25.0 / 25.4 / 25.5 / 25.5,
`typ_size_um` 0.512, `temp_c` −3.45, `rh_pct` 81.50, `press_pa` 98234.

**Befehle** über `control` (ASCII ohne Zeilenende; die Firmware versteht sie auch über Serial):

| Befehl | Wirkung |
|---|---|
| `TIME <unix_ms>` | Geräteuhr auf UTC setzen. Die App sendet ihn nach jedem Verbindungsaufbau. |
| `HIST <boot_id> <from_seq>` | Gepufferte Pakete ab `from_seq` über `live` erneut senden (Flag `HISTORY`). Anderer `boot_id` → ganzer Puffer. |
| `CLEAN` | Lüfterreinigung des SPS30 starten (ca. 10 s, Flag `SPS30_CLEANING`). |

**`info`**, Beispiel:
`{"id":"FS-A1B2C3","fw":"0.1.0","fmt":1,"boot_id":305419896,"seq":1234,"synced":true,"hist_from_seq":514,"fs_used":1234567,"fs_total":5767168,"sps30":"ok","bme280":"ok"}`

## Schnittstelle 2: HTTP-API (android-app → server)

`POST /api/v1/measurements` mit Header `Authorization: Bearer <geräte-token>`, höchstens
1000 Datensätze pro Request:

```json
{
  "device_id": "FS-A1B2C3",
  "app_version": "0.1.0",
  "records": [{
    "boot_id": 305419896, "seq": 1234, "uptime_ms": 6170000, "flags": 1,
    "measured_at": "2026-12-03T12:20:05Z", "time_source": "device",
    "received_at": "2026-12-03T12:20:05.312Z",
    "pm1_0": 3.2, "pm2_5": 4.1, "pm4_0": 4.6, "pm10": 4.9,
    "nc0_5": 21.3, "nc1_0": 25.0, "nc2_5": 25.4, "nc4_0": 25.5, "nc10": 25.5,
    "typ_size_um": 0.512, "temp_c": -3.45, "rh_pct": 81.5, "press_pa": 98234,
    "lat": 50.110600, "lon": 8.682100, "alt_m": 112.4, "loc_accuracy_m": 4.0,
    "loc_time": "2026-12-03T12:20:04.900Z"
  }]
}
```

- `time_source`: `device` (aus `utc_s`), `reconstructed` (über die Zuordnung `uptime_ms` ↔ UTC
  desselben `boot_id`), `received` (Notlösung: Empfangszeit der App).
- Positionsfelder sind `null`, wenn kein passender GPS-Fix vorlag.
- Antworten: `200 {"accepted": n, "duplicates": m}` · `400` Validierungsfehler · `401` Token ungültig
  oder passt nicht zu `device_id` · `413` zu groß · `429` Rate-Limit.

## Offene Punkte (vor der Umsetzung nachfragen)

- Board und Flashgröße (Annahme: ESP32-C5-DevKitC-1 mit 8 MB Flash), genauer FQBN, I2C-Pins
- Android-`applicationId` bzw. Package-Name
- Server: Domain, Zielsystem, Backup-Konzept
- Farbskala der Karte: Quelle der Schwellenwerte (z. B. Europäischer Luftqualitätsindex der EEA)
- Methode der Feuchtekorrektur (erst Daten sammeln, dann entscheiden)
