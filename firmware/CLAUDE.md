# firmware/ – ESP32-C5 (Arduino)

Liest SPS30 und BME280 über I2C und erzeugt alle 5 s einen Datensatz. Ausgabe gleichzeitig
1. als CSV-Zeile über `Serial`,
2. als BLE-Notification (GATT, Paket und Befehle: siehe Root-CLAUDE.md),
3. als Zeile in einer CSV-Datei im internen Flash (LittleFS).

Hardware bewusst minimal: keine SD-Karte, keine RTC, kein GPS. Die Uhrzeit kommt nur per
`TIME`-Befehl vom Handy (oder über Serial); bis dahin bleibt `utc` leer und `TIME_SYNCED` aus.

## Toolchain

- Arduino-ESP32-Core **4.0.x** (seit 19.11.2026 stabil, basiert auf ESP-IDF 6.1.1). Die
  BLE-Bibliothek wurde in 4.0 neu geschrieben: Code und Beispiele für Core 3.x nicht ungeprüft
  übernehmen. Referenz sind die Beispiele der installierten Core-Version.
- Nur `arduino-cli`. Core-Version, Bibliotheksversionen und FQBN samt Board-Optionen sind im
  Profil `c5` in `feinstaub/sketch.yaml` gepinnt.
  Boardverwalter-URL: `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
- Bibliotheken: `Sensirion I2C SPS30` (github.com/Sensirion/arduino-i2c-sps30) und
  `Adafruit BME280 Library`. BLE, LittleFS, Preferences und Wire kommen aus dem Core.
  Weitere Bibliotheken nur nach Rücksprache.
- Baut eine Bibliothek nicht mit Core 4.0: melden, nicht eigenmächtig die Core-Version wechseln.

## Befehle

```sh
cd firmware/feinstaub
arduino-cli compile --profile c5                       # bauen
arduino-cli compile --profile c5 -u -p $PORT           # bauen und flashen
arduino-cli monitor -p $PORT -c baudrate=115200        # serielle Ausgabe ansehen
make -C ../test                                        # Host-Tests (g++), ohne Hardware
python3 ../tools/fetch_csv.py -p $PORT --out ./csv     # CSV-Dateien vom Gerät holen
```

`$PORT`: `/dev/ttyUSB0` (USB-UART-Bridge) oder `/dev/ttyACM0` (nativer USB-Port). Die Board-Option
„USB CDC On Boot" entscheidet, an welchem Port `Serial` ausgibt; sie steht im FQBN in `sketch.yaml`.
Verfügbare FQBNs: `arduino-cli board listall esp32`, Optionen: `arduino-cli board details -b <fqbn>`.

## Struktur

```
firmware/
├── feinstaub/
│   ├── feinstaub.ino        # nur setup()/loop() und Verdrahtung der Module
│   ├── sketch.yaml          # Profil c5: FQBN, Core- und Bibliotheksversionen
│   ├── partitions.csv       # großer LittleFS-Bereich (Label "spiffs")
│   └── src/
│       ├── config.h         # Pins, Intervalle, Puffergrößen, FW_VERSION
│       ├── core/            # reine Logik ohne Arduino-Header → host-testbar
│       │   ├── record.*     # Datensatz, 5-s-Mittelwerte
│       │   ├── packet.*     # BLE-Paket v1 kodieren
│       │   ├── csv.*        # CSV-Zeile formatieren
│       │   ├── command.*    # Befehlsparser (Serial und BLE)
│       │   └── ringbuffer.h # History-Puffer
│       ├── sensors.*        # SPS30, BME280
│       ├── ble_link.*       # GATT-Server
│       ├── storage.*        # LittleFS, Dateirotation
│       └── clock.*          # UTC-Uhr
├── test/                    # Makefile + Host-Tests für src/core
└── tools/fetch_csv.py       # CSV über Serial herunterladen (pyserial)
```

## Messablauf

- SPS30: Messung beim Start im Float-Format beginnen, jede Sekunde lesen (wenn Daten bereit) und
  über 5 s mitteln. In den ersten 30 s nach Messstart `SPS30_WARMUP` setzen.
- BME280: Forced Mode, Oversampling ×1, Filter aus, eine Messung pro Zyklus (minimiert Eigenerwärmung).
- Zyklus alle 5000 ms über `millis()`; Zeitstempel = Ende des Messfensters.
- Reihenfolge je Zyklus: CSV-Zeile auf `Serial` → BLE-Notify (falls verbunden und abonniert)
  → History-Puffer → CSV-Schreibpuffer.
- Sensorfehler: Wert als fehlend markieren, Flag setzen, Sensor periodisch neu initialisieren.
  Der 5-s-Zyklus läuft immer weiter.

## CSV (Serial und Datei identisch)

```
device_id,boot_id,seq,uptime_ms,utc,flags,pm1_0,pm2_5,pm4_0,pm10,nc0_5,nc1_0,nc2_5,nc4_0,nc10,typ_size_um,temp_c,rh_pct,press_pa
FS-A1B2C3,305419896,1234,6170000,2026-12-03T12:20:05Z,1,3.2,4.1,4.6,4.9,21.3,25.0,25.4,25.5,25.5,0.512,-3.45,81.50,98234
```

- Komma als Trenner, Dezimalpunkt, Nachkommastellen entsprechend der BLE-Auflösung.
  `utc` bleibt leer bis zur Synchronisation, fehlende Werte bleiben leer.
- Header beim Start auf `Serial` und am Anfang jeder Datei.
- Alle anderen eigenen seriellen Ausgaben beginnen mit `#`; Core-Debug-Level „None".
  ROM-Bootmeldungen nach einem Reset lassen sich nicht unterdrücken, Auswerter erkennen
  Datenzeilen deshalb am Präfix `FS-`.

## Speicher (LittleFS)

- Eine Datei je Start: `/log/<boot_id>_<n>.csv`, ab 512 KB neue Datei mit `n+1`.
- Zeilen im RAM puffern, alle 60 s schreiben und flushen (schont den Flash; ein Stromausfall
  kostet höchstens 60 s, die Daten liegen meist ohnehin schon in der App).
- Freier Platz < 10 % → älteste Dateien löschen. Schreibfehler → `STORAGE_ERROR`.
- Die CSV enthält keine Position; sie ist ein Backup. Bedarf ca. 2 MB pro Tag Dauerbetrieb.
- `partitions.csv`: App-Partition so klein wie sinnvoll, LittleFS bekommt den Rest. Label `spiffs`,
  weil `LittleFS.begin()` dieses Label standardmäßig erwartet.

## Serielle Befehle (115200 Baud, zeilenweise)

`TIME <unix_ms>` und `CLEAN` wie über BLE, zusätzlich `INFO` (Antwort `#INFO {json}`), `LS`,
`DUMP <datei>`, `RM <datei>`. `DUMP` pausiert die Live-Ausgabe und rahmt den Dateiinhalt mit
`#BEGIN <datei> <bytes>` und `#END <datei> <crc32>`; `tools/fetch_csv.py` prüft die CRC.

## BLE

- GATT, Paket und Befehle exakt nach Root-CLAUDE.md. Nur eine Verbindung; nach einem
  Disconnect sofort wieder advertisen.
- In BLE-Callbacks nichts Langsames: Befehle in eine FreeRTOS-Queue legen und in `loop()` abarbeiten.
- History-Puffer im RAM für mindestens 1 h (720 Pakete). Replay gedrosselt (z. B. 1 Paket
  pro 20 ms), Live-Pakete haben Vorrang.
- Ausgehandelte MTU prüfen (mindestens 49 nötig), sonst Fehler loggen.
- `TIME` nur akzeptieren, wenn der Wert plausibel ist (nach 2026-01-01).
- WLAN bleibt aus.

## Hardware-Hinweise

- SPS30: Versorgung 5 V ± 10 %, SDA/SCL sind 3,3-V-kompatibel. SEL beim Einschalten auf GND
  = I2C (offen = UART). Adresse 0x69. Bei Kabeln über 20 cm empfiehlt Sensirion UART statt I2C.
- BME280: 3,3 V, Adresse 0x76 (SDO an GND) oder 0x77. Am Lufteinlass des SPS30 montieren, nicht
  neben ESP32 oder Lüfterauslass (Abwärme verfälscht Temperatur und Feuchte).
- I2C-Pull-ups nur nach 3,3 V, die GPIOs des ESP32 sind nicht 5-V-tolerant. I2C mit 100 kHz.
- Pins nur in `config.h` definieren; Strapping-Pins laut ESP32-C5-Datenblatt meiden.

## Code-Regeln

- Nicht blockieren: kein `delay()` über 10 ms im Hauptpfad, Zeitsteuerung über `millis()`.
- Pakete Byte für Byte serialisieren, kein `memcpy` von Structs (Alignment, Endianness).
- Im 5-s-Pfad keine `String`-Verkettung, sondern `snprintf` in feste Puffer.
- Die Uhr läuft nur in UTC (`settimeofday`/`time`), keine Zeitzonen auf dem Gerät.
- `FW_VERSION` in `config.h` bei jeder Änderung anheben (SemVer).
- Kein „Erase All Flash" ohne Rücksprache: löscht CSV-Dateien und Startzähler.

## Tests

- Host-Tests für alles unter `src/core/`: Testvektor aus der Root-CLAUDE.md, CSV-Beispielzeile,
  Befehlsparser, Ringpuffer, Mittelwerte, fehlende Werte und Flags.
- Auf Hardware: serielle Ausgabe prüfen; BLE mit nRF Connect testen (Notify auf `live`
  abonnieren, `TIME` schreiben, `info` lesen).
