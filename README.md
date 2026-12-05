# MANUAL — Dual Performance Trigger

**Stand: 2026-12-05 · Rev. A / Konzept, keine Fertigungsfreigabe.**

Zwei vorhandene Arcade-Taster, je ein GATE/TRIG/LATCH-Wahlschalter und eine 0/5-V-Ausgangsbuchse. Beide Kanäle sind unabhängig und funktionieren ohne weitere Module. Optional später als Performance-Expander für [PULSE](https://github.com/lo-phi92/eurorack-sequencer) über [Modular Link](https://github.com/lo-phi92/modular-link); kein eigener Clock-Master, keine Abhängigkeit von einem Host.

## Einstieg

| Datei | Inhalt |
|---|---|
| [KONZEPT.md](KONZEPT.md) | Funktionen, Bedienung und offene Entscheidungen |
| [hardware/ENTWURF.md](hardware/ENTWURF.md) | Mechanik, Elektronik, Pinbelegung, Modular Link und Wiederverwendung aus Dual Logic |
| [hardware/bom.csv](hardware/bom.csv) | Vorläufige Teileliste, keine Bestellliste |
| [firmware/README.md](firmware/README.md) | Zustandslogik, Timing und geplante Tests |
| [PRUEFUNG.md](PRUEFUNG.md) | Kurzer Entwicklungsplan, Abnahmekriterien, Status |
| [AGENTS.md](AGENTS.md) | Arbeitsregeln für Entwicklungsagenten |

## Aktueller Stand

- Zwei Arcade-Taster, zwei Ausgänge und je ein mechanischer Wahlschalter: gewählte Produktrichtung.
- Gate, Trigger, Latch; 8 HP als mechanisches Arbeitsziel, nicht verifiziert.
- ATmega328PB vom Eigentümer bestätigt (2026-12-05); 5 V, externer 16-MHz-Quarz, ISP/Atmel-ICE. Bevorzugter Gehäusekandidat: kompakter ATmega328PB-MU (QFN32, 5 × 5 mm); AU/TQFP32 als Rückfalloption. Gehäuse und Beschaffung vor CAD bestätigen.
- RS-485/SYNC als spätere Expander-Option, abgestimmt auf PULSE HW-07.
- Noch kein KiCad-Schaltplan, kein PCB, keine implementierte oder getestete Firmware.

Alle Dokumente sind bewusst kompakt. Entscheidungen und offene Punkte stehen jeweils direkt beim betroffenen Entwurf; keine zusätzlichen Architektur- oder Entscheidungsregister. Keine Bestellungen oder Fertigungsfreigabe durch diesen Commit.
