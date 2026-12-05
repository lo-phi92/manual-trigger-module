# Hardware — Rev. A

Konzept, keine elektrische oder mechanische Freigabe. Quellen aus Dual Logic (DLM) sind unten auf einen konkreten Stand fixiert; dessen H3-Schaltplan ist ein Entwurf, keine validierte Schaltung. Nur übertragbare Blöcke übernehmen.

## 1. Mechanik

![Frontplattenstudie](panel-study.svg)

8 HP ≈ 40,3 mm nominale Panelbreite (40,64 mm Raster), 128,5 mm Höhe. Arbeitsannahmen: Tasterfront Ø33 mm, rückseitige Hülle Ø36 mm (nicht gemessen!), Zentren x=20,15 mm, y=61/99 mm; Hüllen reichen y=43–117 mm und x=2,15–38,15 mm. Bei DLM wurde ein vorläufiger PCB-Höhenbereich y=10,25–118,25 mm genutzt. Hier nicht auf Tasterkörper oder konkrete Rails übertragen, sondern separat überprüfen. Obere Hauptplatine als Studie 38×30 mm, y=10,25–40,25 mm; grob 2,75 mm Abstand zur angenommenen ersten Tasterhülle. Kein Beweis für Lötfahnen, Steckschuhe, Leitungen, Kabelbiegung, Schrauben, Schalterhöhe oder Racktiefe.

- Jacks oben, darunter Moduswahl und LEDs, zwei zentral gestapelte Arcade-Taster. Taster eigenständig am Panel verschraubt; flexible, zugentlastete Steckleitungen zur PCB.
- DLM-Praxis: Thonkiconn WQP518MA/PJ398SM-Kandidat, nominal ~10 mm Abstand Panelrückseite zur PCB-Komponentenseite; reale Varianten und Montagesitz prüfen. Keine alten Potis oder Displays nötig.
- Zwei Buchsen als PCB-Träger nur nach Stabilitäts-/Verdrehprüfung; optional Schalterbefestigung oder gedruckter Halter, falls nötig.
- 38×30 mm = 1.140 mm² brutto; Link mit zwei IDC-Headern, Schutz, Abschluss und SYNC-Empfänger vorläufig 200–350 mm² (~18–31 %). Bauteilhöhen beider Seiten, Stecker und Kabel berücksichtigen. Falls zu eng, PCB in den Tiefenraum erweitern, zweite PCB oder 10 HP prüfen. Keine Maße als Fertigungsdaten verwenden.
- Schwarzes FR4, Beschriftung, Panelstärke und Befestigung erst nach Belastungs- und Passformprüfung. Arcade-Kräfte nicht auf Buchsenlötstellen übertragen.

## 2. Funktionsblöcke

```mermaid
flowchart LR
  P[Eurorack 10-polig] --> R[5-V-Versorgung]
  R --> MCU[ATmega328PB 16 MHz]
  B[2 Arcade-Taster] --> MCU
  M[2 ON-OFF-ON Schalter] --> MCU
  MCU --> O[2 geschützte Gate-Ausgänge]
  MCU --> L[2 Status-LEDs]
  ISP[Atmel-ICE ISP] --- MCU
  MCU <--> RS[RS-485 Transceiver optional]
  RS <--> LINK[Modular Link IN / THRU]
  LINK --> SYNC[3,3-V-SYNC Empfänger]
  SYNC --> MCU
```

**Versorgung:** DLM H3 verwendet 10-poligen Eurorack-Anschluss, SS14-Serienschutz und L78M05CDT (TO-252) als Kandidat, lokale 5 V. Für MANUAL bevorzugt dieselbe Topologie, aber nur benötigte Rails belasten; −12 V wird für die derzeitige Funktion nicht benötigt. Exakte Schutzpolung, Filter, Abblockung, Reglerstabilität, Verpolung, Stecker-Pinout, Verlustleistung und Rückstrom neu prüfen. Beispiel linear: bei angenommenen 30/60 mA und ideal 12→5 V ohne Diodenabfall 0,21/0,42 W, nicht gemessener Strombedarf. LED-/RS-485-Maximallast und Gehäusewärme einrechnen. DLMs −5-V-Referenz und ADC-Frontends entfallen.

**MCU:** ATmega328PB vom Eigentümer am 2026-12-05 bestätigt. Bevorzugter, noch zu prüfender Gehäusekandidat ATmega328PB-MU (QFN32, nominell 5 × 5 mm), ATmega328PB-AU (TQFP32, nominell 7 × 7 mm) als Rückfalloption. Kein Wechsel zu ATtiny oder UPDI. Externer passiver 16-MHz-Quarz für nominal exakte UART-Baudrate bei 1 Mbit/s; tatsächliche Takt-, UART- und Temperaturmargen prüfen. Vor CAD exaktes Package-Pinout, Exposed-Pad-Anbindung gemäß Hersteller, Footprint, Assembly-Verfügbarkeit und Kosten prüfen. Die nachstehende Tabelle bleibt ausdrücklich der bisherige AU/TQFP-Referenzplan und darf nicht ungeprüft als MU-Pinplan verwendet werden. 16 MHz Quarz X322516MRB4SI als DLM-Kandidat; DLM H3 nutzt 27 pF Lastkondensatoren (nur Startwert, CL=18 pF und angenommene 4,5 pF Streuung). VCC/AVCC versorgen und abblocken, AREF gemäß Datenblatt; RESET/ISP und Brownout prüfen. Kein USB, keine Display-Schieberegister.

**Bedienelemente:** Taster NO gegen GND, aktive LOW-Eingänge; interner oder externer Pull-up nach Leitungs-/Störprüfung. Keine Netzspannung. ON-OFF-ON SPDT: gemeinsamer Kontakt GND, je ein Kontakt an GPIO mit Pull-up; Schalterpositionen 01/11/10, 00 ungültig. Entprellung für Taster und Schalter. Kabelanschluss mit Sicherung gegen Vertauschung/Abziehen; keine Tasterabmessungen oder LED-Spannung aus Beispielprodukt auf Bestand übertragen.

**Ausgänge:** DLM H3 verwendet direkten GPIO mit 2,2 kΩ in Serie (1206 als Kandidat). Als erster Vergleich übernehmen, aber **nicht als freigegebene Schutzlösung**. Idealer 5-V-Treiber ergibt 4,10/4,78/4,89 V an 10/47/100 kΩ Last. Bei −12 V extern, idealer 5-V-HIGH und 2,2 kΩ nominell ca. 7,73 mA / 131 mW; bei 5,5 V und 2,09 kΩ ca. 8,37 mA / 147 mW. Kein Nachweis zulässiger Pin-Injektionsströme, Ausgangstreiberstress oder Power-off-Rail-Anhebung. MCU-Reset ist hochohmig. Externe Schutz-/Pufferstufe und definierter Reset-Zustand gegen Last-/Kostenbudget vergleichen. Beide Ausgänge unter ±12 V, GND-Kurzschluss, Gegentreiber und ausgeschaltetem Modul prüfen. DLM-Ergebnisse nur nach Prüfung identischer Topologie/Versorgung/Lastbedingungen wiederverwenden. LEDs separat treiben, Widerstand nach VF und Helligkeit; LED-Last nicht an den Jack hängen.

## 3. Provisorischer Pinplan (TQFP32)

Aus DLM H2 übernommene Package-Pin-/Mux-Tabelle, MANUAL neu zugeordnet; nicht unabhängig re-auditiert. Vor CAD mit DS40001906C/aktuellem DFP prüfen.

| Pin | Pad | MANUAL |
|---:|---|---|
| 1 | PD3 / INT1 | BTN_B_N |
| 2 | PD4 | OUT_A |
| 3 | PE0 / ICP4 | Reserve |
| 4,5 | VCC,GND | Versorgung |
| 6 | PE1 | RS485_DIR |
| 7,8 | PB6/PB7 | XTAL1/2 |
| 9 | PD5 | OUT_B |
| 10,11 | PD6,PD7 | LED_A, LED_B |
| 12 | PB0 / ICP1 | SYNC_IN (optional) |
| 13,14 | PB1,PB2 | Reserve (optionale LED-Treiber) |
| 15,16,17 | PB3,PB4,PB5 | ISP MOSI/MISO/SCK |
| 18,19,20,21,22 | AVCC,PE2,AREF,GND,PE3 | Versorgung/Referenz; PE2/3 Reserve |
| 23,24 | PC0,PC1 | MODE_A_G_N, MODE_A_L_N |
| 25,26 | PC2,PC3 | MODE_B_G_N, MODE_B_L_N |
| 27,28 | PC4,PC5 | Reserve |
| 29 | PC6 | RESET |
| 30,31 | PD0/RXD0,PD1/TXD0 | RS485_RX, RS485_TX |
| 32 | PD2 / INT0 | BTN_A_N |

14 Funktionspads einschließlich optionalem Link, 7 frei außerhalb ISP/Quarz/Reset/Versorgung. ISP wie DLM: 2×3 1,27 mm, 1 MISO / 2 VTG / 3 SCK / 4 MOSI / 5 RESET / 6 GND. VTG sense, nicht ungeprüft vom Programmer speisen. Kabel-/Adapterorientierung prüfen. PB0 ICP1 und Timer1 mögliche SYNC-Zeitmessung; Timerressourcen und ISR-Latenzen noch nicht final.

## 4. Modular Link — PULSE-kompatibel

Referenz: [PULSE HW-07](https://github.com/lo-phi92/eurorack-sequencer/blob/main/docs/hardware/components/Expander.md). Dort RS-485 1 Mbit/s, 6-polig mit SYNC und passive Daisy Chain als Architektur festgelegt. **Keinen zweiten Busstandard entwickeln.** MANUAL ist Slave, sendet nur nach adressierter Host-Anfrage. Eigene 5-V-Versorgung, kein Link-Strom. Bei fehlendem Host bleiben lokale Funktionen verfügbar. Kein Clock-Sender auf MANUAL.

| Pin | Signal |
|---:|---|
| 1 | GND |
| 2 | A |
| 3 | B |
| 4 | GND |
| 5 | SYNC (nur Eingang) |
| 6 | GND |

PULSE-Vorschlag, noch vor Pinfreeze gemeinsame Orientierung und A/B-Polarität bestätigen. Zwei identische kodierte 2×3 IDC-Header (IN/THRU) passiv parallel; 120 Ω an physischen Busenden zuschaltbar, nicht an Zwischenmodulen. Kurze Stubs, Kabelimpedanz/Flanken und Failsafe prüfen; PULSE-Testziel 50 cm Gesamtlänge, keine garantierte Reichweite. Kein Hotplug voraussetzen.

- 5-V-Half-Duplex-Transceiver: Kandidat für Prüfung THVD1450 (3–5,5 V Familie, exakte Variante/Versorgung/Flanken/Power-off/PCBA verifizieren). Alternativ langsamerer 1-Mbit/s-tauglicher Typ. DIR mit Pull-down: Empfänger aktiv, Bus-Treiber deaktiviert bei Reset; DE und /RE zusammen wie PULSE. MCU-TX ist im Reset hochohmig. Schutz und off-state Buslast prüfen.
- SYNC nominal 0–3,3 V vom PULSE-Host. ATmega 5 V direkt ist wegen knapper HIGH-Marge kein bevorzugter Entwurf. 5-V-TTL-kompatibler Schmitt-Puffer (74AHCT1G17 Kandidat), mit geeignetem Serienwiderstand/definiertem Ruhezustand; exakte VIH/VIL, Ioff/Power-off, Schutz und 3,3-V-Treiber-Fanout prüfen. Kein direkter ungeschützter MCU-Pin am Kabel. SYNC darf später PPQN oder Commit/Übernahmeimpulse führen, Semantik gemeinsam mit PULSE definieren. Kein eigener SYNC-Treiber erforderlich.
- Link optional bestückbar planen. Auch ohne Transceiver/Puffer definierte MCU-Eingänge, keine Störung der lokalen Funktion. Kein finaler Protokoll- oder Schaltplanstand.

## 5. Wiederverwendung statt Neuentwicklung

| DLM-Quelle | Übernahme / Grenze |
|---|---|
| [Anforderungen](https://github.com/lo-phi92/dual-logic-module/blob/57defc2c6134ce3544ae6c48dd13d64de5e8f3fe/REQUIREMENTS.md), [Inventory](https://github.com/lo-phi92/dual-logic-module/blob/57defc2c6134ce3544ae6c48dd13d64de5e8f3fe/docs/component-inventory.md) | Fertigung, CAD, Bauteilfamilien, mechanischer Stack, Schutz- und Prüfziele; andere Modulbreite/Bedienelemente |
| [Pin contract](https://github.com/lo-phi92/dual-logic-module/blob/57defc2c6134ce3544ae6c48dd13d64de5e8f3fe/docs/pin-interface-contract.md) | TQFP-Pinaudit, ISP, Quarz, Versorgung; neue GPIO-Zuordnung |
| [H3 Schaltplan](https://github.com/lo-phi92/dual-logic-module/blob/57defc2c6134ce3544ae6c48dd13d64de5e8f3fe/hardware/h3-v0.1/dual_logic_module_h3.kicad_sch), [BOM](https://github.com/lo-phi92/dual-logic-module/blob/57defc2c6134ce3544ae6c48dd13d64de5e8f3fe/hardware/h3-v0.1/bom.csv) | Wiederverwendbare MCU-, Power-, ISP- und Ausgangsblöcke als Referenz, kein kopierter freigegebener Schutz |
| [I/O-Analyse](https://github.com/lo-phi92/dual-logic-module/blob/57defc2c6134ce3544ae6c48dd13d64de5e8f3fe/docs/research/io-protection-feasibility.md) | Last-/Fehlerrechnungen, offene Rail-Injection-/Power-off-Risiken |
| [Toolchain](https://github.com/lo-phi92/dual-logic-module/blob/57defc2c6134ce3544ae6c48dd13d64de5e8f3fe/docs/toolchain.md) | KiCad 10.0.8 Linux-Pin und Installationsmethode; macOS 10.0.3 berichtet, Kompatibilität tatsächlich prüfen |
| [Core](https://github.com/lo-phi92/dual-logic-module/blob/57defc2c6134ce3544ae6c48dd13d64de5e8f3fe/firmware/include/core.hpp), [Tests](https://github.com/lo-phi92/dual-logic-module/blob/57defc2c6134ce3544ae6c48dd13d64de5e8f3fe/firmware/tests/test_core.cpp) | Portable zeitbasierte C++-Architektur, deterministische Tests, Wraparound und keine blockierenden Delays; neue, deutlich einfachere Logik |
| [Verification](https://github.com/lo-phi92/dual-logic-module/blob/57defc2c6134ce3544ae6c48dd13d64de5e8f3fe/docs/verification.md) | ERC/DRC, Netzliste, Quellenstatus, reale Tests und Freigabegrenzen |

DLM-Stand: Commit 57defc2c6134ce3544ae6c48dd13d64de5e8f3fe (H3 gemergt). ERC-/Host-Test-Nachweise gelten nur für DLM. Keine neue Schaltung, kein neues CAD und keine neuen Hardwaremessungen in MANUAL. Herstellerdaten/Catalog-Snapshots werden aus DLM referenziert, nicht als aktuell neu geprüft ausgegeben.
