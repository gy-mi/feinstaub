# android-app/ – Kotlin-App

Verbindet sich per BLE mit der Messstation, empfängt die Messpakete, ergänzt GPS-Position und
Empfangszeit, speichert alles lokal und lädt es per HTTPS auf den Server. Die Aufzeichnung läuft
als Foreground Service weiter, wenn der Bildschirm aus ist. Paketformat, Befehle und API:
siehe Root-CLAUDE.md.

## Stack

- Kotlin, Jetpack Compose (Material 3), eine Activity, MVVM (ViewModel + StateFlow), Coroutines
- Gradle Kotlin DSL mit Version Catalog `gradle/libs.versions.toml`
- minSdk 29; compileSdk = targetSdk = aktuelles stabiles API-Level
- Room (lokale DB), WorkManager (Upload), DataStore (Einstellungen),
  OkHttp + kotlinx.serialization (HTTP/JSON), Play-Services-Location (`FusedLocationProviderClient`)
- BLE über die Plattform-API `android.bluetooth` mit eigener, serialisierter Operations-Queue.
  Keine Fremd-BLE-Bibliothek ohne Rücksprache.
- Kein DI-Framework, ein einfacher `AppContainer` genügt.

## Befehle

```sh
cd android-app
./gradlew assembleDebug        # bauen
./gradlew testDebugUnitTest    # JVM-Unit-Tests
./gradlew lint
./gradlew installDebug         # auf angeschlossenes Gerät installieren
```

## Struktur (Package-Wurzel noch offen, siehe Root-CLAUDE.md)

```
app/src/main/java/<package>/
├── ble/        # Scan, Verbindung, GATT-Queue, Paket-Decoder v1, Befehle
├── location/   # GPS-Track aufzeichnen, Position zu Zeitstempel interpolieren
├── data/       # Room-Entities, DAOs, Repository
├── upload/     # Worker, API-Client, JSON-Modelle
├── service/    # RecordingService (Foreground Service)
└── ui/         # Compose-Screens: Live, Verlauf, Einstellungen
```

## Ablauf

1. Scan nach der Service-UUID. Der Nutzer wählt einmal seine Station (`device_id` wird
   gespeichert), danach verbindet die App automatisch.
2. Nach dem Verbinden, strikt nacheinander: MTU 247 anfordern → Notifications auf `live`
   aktivieren (CCCD) → `info` lesen → `TIME <jetzt_ms>` senden → bei Lücke
   `HIST <boot_id> <letzte_seq+1>` senden.
3. Pro Paket: dekodieren, `received_at` setzen, `measured_at` bestimmen, Position zuordnen,
   in Room speichern. Duplikate über `(device_id, boot_id, seq)` ignorieren.
4. Der Upload-Worker sendet noch nicht hochgeladene Datensätze in Batches (≤ 500) und markiert
   sie nach HTTP 200 als hochgeladen.

## Zeit

- Intern nur `Instant` bzw. epoch-ms in UTC. Anzeige über `ZoneId.systemDefault()`.
- `measured_at`: `utc_s`, wenn `TIME_SYNCED` gesetzt ist (`time_source = "device"`). Sonst
  rekonstruiert aus einer bekannten Zuordnung `uptime_ms` ↔ UTC desselben `boot_id`
  (`"reconstructed"`, Überlauf von `uptime_ms` beachten). Sonst `received_at` (`"received"`).

## Position

- Eigener GPS-Track unabhängig von BLE: Fused Location, hohe Genauigkeit, Intervall 1 s,
  Tabelle `location_fix`.
- Position eines Messwerts = lineare Interpolation zwischen den Fixes um `measured_at`. Liegt kein
  Fix innerhalb von ±10 s, bleibt die Position `null`; nie eine veraltete Position anhängen.
- Höhe, Genauigkeit und Fix-Zeit mitspeichern. Nachgesendete Pakete (`HISTORY`) bekommen so
  ebenfalls die richtige Position.

## Hintergrundbetrieb und Berechtigungen

- `RecordingService` als Foreground Service mit `foregroundServiceType="connectedDevice|location"`.
  Manifest: `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_CONNECTED_DEVICE`, `FOREGROUND_SERVICE_LOCATION`.
- Laufzeitberechtigungen: `BLUETOOTH_SCAN` (mit `neverForLocation`) und `BLUETOOTH_CONNECT` ab
  API 31, `ACCESS_FINE_LOCATION`, `POST_NOTIFICATIONS` ab API 33. Bis API 30 zusätzlich
  `BLUETOOTH` und `BLUETOOTH_ADMIN` mit `maxSdkVersion="30"`.
- Den Service nur aus dem Vordergrund starten; dann ist keine Hintergrund-Standortberechtigung nötig.
- Manche Hersteller beenden Hintergrunddienste trotzdem (siehe dontkillmyapp.com); in den
  Einstellungen einen Hinweis mit Link zu den Akku-Einstellungen anzeigen.

## BLE-Regeln

- GATT-Operationen strikt nacheinander über die Queue, jede mit Timeout.
- Bei Disconnect `gatt.close()`; Reconnect mit Backoff (1 s bis max. 30 s). Status 133 → Reconnect.
- Pakete mit `fmt != 1` oder falscher Länge verwerfen und loggen, nie abstürzen.
- Notifications kommen bei History-Replay in Schüben: nicht im Callback verarbeiten, sondern über
  einen Channel an eine Coroutine weitergeben.
- Keine BLE-Kopplung (Bonding) nötig.

## Upload

- Nur HTTPS, kein Cleartext. Server-URL und Geräte-Token in den Einstellungen (DataStore);
  das Token nie loggen.
- WorkManager: eindeutige Arbeit `upload`, Constraint „Netz verbunden", exponentielles Backoff,
  nach neuen Daten höchstens etwa einmal pro Minute anstoßen.
- `429` und `5xx` → erneut versuchen. `400` → Batch nicht endlos wiederholen, Fehler anzeigen.
  `401` → Token-Problem in der UI melden.

## UI (Deutsch)

- **Live:** aktuelle Werte, Status von Verbindung, GPS und Upload (Anzahl offener Datensätze).
- **Verlauf:** Liste bzw. Diagramm der letzten Messungen, Zeiten in Lokalzeit.
- **Einstellungen:** Station wählen, Server-URL, Token, Lüfterreinigung (`CLEAN`), Akku-Hinweis.

## Tests

- JVM-Unit-Tests: Paket-Decoder mit dem Testvektor aus der Root-CLAUDE.md, Zeitrekonstruktion,
  Positionsinterpolation, JSON-Serialisierung gegen das Beispiel aus der Root-CLAUDE.md.
- Room-DAO-Tests instrumentiert oder mit Robolectric.
- BLE-Schicht hinter einem Interface, damit ViewModels mit einer Fake-Station testbar sind.
