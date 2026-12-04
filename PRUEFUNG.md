# Entwicklung und Prüfung

Stand 2026-12-05. **Alle MANUAL-Prüfungen offen.** Dieses Repository enthält nur den ersten Entwurf. Übernommene Quellen sind Referenzen, keine MANUAL-Testberichte.

| Schritt | Inhalt und Abnahme | Status |
|---|---|---|
| 1 Konzept | F1–F5, M1–M2, E1–E3, S1–S2 in KONZEPT.md; offene Werte markieren | Entwurf vorhanden |
| 2 Mechanik | Bestandstaster vermessen, Schalter/Buchsen prüfen, Rail-/Case-/Kabel-Keepouts, Montage/Belastung, 1:1 Panel, PCB-Floorplan | Offen |
| 3 Elektrik | DLM H3 Power/MCU/ISP referenzieren, Schutz und Worst-Case-Last neu analysieren, Link-Pinout/SYNC/Power-off mit PULSE abgleichen, exact MPN und Datenblätter | Offen |
| 4 Firmware-Core | Spezifikation bestätigen, portable Tests laut firmware/README.md, keine Hardwareabhängigkeit | Offen |
| 5 Schaltplan | KiCad 10 kompatibel und portable Libraries, Netzliste/Pinout, ERC, BOM und Review; Ausgangs-/Power-off-Gaps explizit | Offen |
| 6 AVR | Tatsächlicher Target-Build, ISP, Ressourcen, Timing unter Last, Reset und Boot | Offen |
| 7 Layout | Zwei Layer / einseitig SMD prüfen, DRC, Schaltplan-Parität, 3D und Passform, BOM/CPL/Gerber-Review | Offen |
| 8 Freigabe | Unabhängiger Review und Eigentümerfreigabe für Herstellung; danach gestufter strombegrenzter Bench-Test und erst nach gemessener Sicherheit Rack-Freigabe | Offen |

Prüfprotokolle bei der jeweiligen Aufgabe ergänzen: Anforderungs-ID, Quelle/Commit, Toolversion, Befehl, Ergebnis, Artefakt, Restrisiko. Übersprungene Tests sind nicht bestanden.

## Mindestprüfungen Hardware

- E1: 5-V-Rail, Stromaufnahme und Reglerwärme mit LEDs und Link, Start/Reset/Brownout, ISP/Quarz.
- E2: Ausgangspegel bei definierten Lasten, beide Kanäle gleichzeitig; Kurzschluss, ±12 V extern und Gegentreiber inklusive Reset/off, rail injection, Zeitgrenze, sichere Prüfaufbauten und genaue Grenzwerte vor Test. Kein Anschluss an Rack zur Erstprüfung.
- E3: Signalqualität/Buslast, Terminierung, 3,3-V-SYNC-Erkennung und Fanout, unversorgter Expander, Boot ohne Host, 1-Mbit/s-Datenverkehr, Fehler/Timeout und lokales Timing. Keine Hotplug-Garantie.
- M1/M2: Tasterhüllen und -tiefe, Kontakt-/Kabelraum, Buchsen/Schalterstack, Panelbelastung, Montage, reale Rails und Nachbarmodule.
- S1/S2: JLCPCB exakte Assembly-SKUs/MPN, Preis/Verfügbarkeit/Datum, Thonk/Reichelt-/Bestandsabgleich; keine Bestellungen.

## Toolchain

DLM hat KiCad CLI 10.0.8 in Ubuntu 24.04 gepinnt, macOS-Version des Eigentümers 10.0.3 berichtet. [DLM-Toolchain](https://github.com/lo-phi92/dual-logic-module/blob/57defc2c6134ce3544ae6c48dd13d64de5e8f3fe/docs/toolchain.md) und [Installationsskript](https://github.com/lo-phi92/dual-logic-module/blob/57defc2c6134ce3544ae6c48dd13d64de5e8f3fe/scripts/install-kicad.sh) als Vorlage, vor CAD prüfen. Host g++/make und AVR-GCC/binutils/avr-libc bzw. device pack für ATmega328PB gezielt validieren. CI erst mit realen CAD-/Firmwareartefakten aktivieren; keine grünen leeren Tests.

## Nächste konkrete Aufgabe

Mechanische Bestandsdaten erheben und Pin-/Schutzkonzept reviewen. Danach unabhängige Core-Implementierung und erster KiCad-Schaltplan möglich. Keine automatische Delegation oder Freigabe.
