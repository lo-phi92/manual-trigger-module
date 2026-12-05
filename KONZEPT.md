# MANUAL — Produktkonzept Rev. A

Stand 2026-12-05. **Festgelegt** = besprochene Produktrichtung; **Vorschlag** = reversible Entwurfsentscheidung; **Offen** = vor Freigabe zu klären. Die Übernahme aus Dual Logic ist keine Übertragung seiner noch ausstehenden Produktqualifikation.

## Anforderungen

| ID | Status | Anforderung |
|---|---|---|
| F1 | Festgelegt | Zwei gleichwertige, unabhängig bedienbare Arcade-Taster aus dem Bestand, zwei Ausgänge, je ein mechanischer 3-Stufen-Wahlschalter. |
| F2 | Festgelegt | Pro Kanal GATE (solange gedrückt), TRIG (Impuls bei Drücken), LATCH (Umschalten bei Drücken); keine Menüs und kein Display. |
| F3 | Vorschlag | Zwei Status-LEDs zeigen den lokalen Ausgangszustand; optionale Tasterbeleuchtung separat beurteilen. |
| F4 | Festgelegt | Vollständig autonom ohne Bus; spätere Nutzung als PULSE-Slave/Expander vorbereiten. Kein eigenes Clock-Modul und kein eigener Bus-Master in V1. |
| F5 | Vorschlag | Bus meldet entprellte Press-/Release-Ereignisse unabhängig vom lokalen Ausgangsmodus, Schalterstellung und Ausgangszustand. PULSE weist Funktionen zu. Lokale Ausgänge bleiben autonom. |
| M1 | Vorschlag | 3U, 8 HP Arbeitsziel, schwarzes beschriftetes FR4; bestehende Taster bestimmen die reale Breite. |
| M2 | Übernommene Präferenz | Zweilagiges PCB, SMD nur auf einer Seite, THT-Bedienelemente panelwärts; zweites PCB nur bei Bedarf. KiCad 10 auf macOS. |
| E1 | MCU festgelegt; Gehäuse Vorschlag | ATmega328PB (Eigentümerentscheidung 2026-12-05), 5 V, externer 16-MHz-Quarz, AVR-ISP 1,27 mm für Atmel-ICE. MU/QFN32 bevorzugter Kompaktkandidat; AU/TQFP32 Rückfalloption. Gehäuse vor CAD nach Pinout-/PCBA-Prüfung bestätigen. |
| E2 | Übernommenes Schutzziel | Nominal 0/5 V; sichere definierte Zustände bei Boot/Reset, keine Beschädigung bei versehentlicher externer ±12-V-Patchung; Kurzschluss, Ausgang-zu-Ausgang und Power-off/Backfeed prüfen. Exakte Last-/Fehlergrenzen vor Schaltplanfreigabe definieren. |
| E3 | Vorschlag | PULSE-kompatible RS-485/SYNC-Hardware optional bestückbar, 3,3-V-SYNC nur empfangen; keine Versorgung über Link. |
| S1 | Übernommene Vorgabe | JLCPCB PCB/PCBA, SMD aus geeignetem Assembly-Katalog, übrige Komponenten Thonk/Reichelt oder Bestand. Verfügbarkeit und Gesamtkosten vor Optik. |
| S2 | Festgelegt | Entwicklung allein, keine Bestellungen, Fertigungsaufträge oder Inbetriebnahme ohne Eigentümerfreigabe. |

## Bedienung

| Modus | Drücken | Loslassen |
|---|---|---|
| GATE | HIGH | LOW |
| TRIG | HIGH für vorgeschlagene 5 ms | keine Wirkung auf Puls |
| LATCH | Zustand umschalten | keine Wirkung |

Vorschlag: Umschalten des Modus löscht alte Pulse/Latch, setzt LOW; kein neues Trigger-/Latch-Ereignis ohne erneutes Drücken. GATE darf nach Moduswechsel einen bereits stabil gedrückten Taster abbilden. Boot mit gedrücktem Taster: erst nach stabiler Freigabe neu scharf schalten (auch GATE); endgültige Semantik siehe Firmware-Entwurf. Status-LED folgt ausschließlich dem lokalen Ausgang.

## Mögliche PULSE-Belegung (später, nicht V1)

A/B als Fill/Variation, Pattern zurück/vor, Kick/Snare einspielen, Mute oder Reset. Die Zuordnung lebt in PULSE, nicht in der MANUAL-Firmware. Latch- oder Trigger-Modus an der Front beeinflusst nicht die rohen entprellten Busereignisse. Rückmeldung vom Host über optionale beleuchtete Taster erst nach Prüfung der vorhandenen Taster; keine Umdeutung der Ausgangs-LED. Keine Host-gesteuerten Ausgänge in V1.

## Vor Umsetzung zu klären

1. Tatsächlicher Tastertyp, Anzahl, Front-/Mutter-/Kontaktabmessungen, Ausschnitt, Gesamttiefe, LED-Daten, Anschlüsse.
2. Schaltertyp und Betätigung (Kipp- oder Schiebeschalter, ON-OFF-ON bevorzugter Kandidat).
3. Ausgangslast, Schutz- und Fehlerdauer, Boot-/Moduswechselverhalten, Impulslänge und Entprellung.
4. Schnittstelle: elektrisches SYNC, Steckerorientierung, Protokoll und Terminierung mit PULSE abgleichen; keine separate konkurrierende Norm.
