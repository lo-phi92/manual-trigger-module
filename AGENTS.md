# Arbeitsregeln

Lies README.md, KONZEPT.md, hardware/ENTWURF.md, firmware/README.md und PRUEFUNG.md. Halte die Struktur flach; neue Dateien nur bei klarer Aufgabe. Anforderungen und bestätigte Entscheidungen haben Vorrang vor Vorschlägen. Offene Werte als solche markieren.

- Ein abgegrenzter Auftrag pro Branch/PR. Keine parallelen Änderungen an abhängigen Aufgaben, keine eigenmächtige Agentenbeauftragung, keine Selbst-Merges. Eigentümer entscheidet irreversible Fragen und Freigaben.
- Übertragbare DLM-Lösungen mit Quellen/Commit referenzieren; alte Freigaben nicht auf neue Hardware übertragen. Keine DLM-, PULSE- oder Modular-Link-Dateien ohne expliziten Auftrag ändern.
- Datenblatt, Package, Pinout, Footprint, Toleranzen, elektrische Worst Cases und Power-off prüfen. JLCPCB PCBA, Thonk/Reichelt/Bestand, tatsächliche Verfügbarkeit und Gesamtkosten beachten.
- KiCad 10 kompatibel auf macOS, portable Projektdateien, zwei Layer und einseitig SMD bevorzugt. ERC/DRC/Netzparität und reale Mechanik sind getrennte Prüfpunkte.
- Portable nichtblockierende Firmware, deterministische Tests, feste Speichergrenzen, Wraparound, Reset, parallele Kanäle, Timing und UART-Last prüfen.
- Dokumentiere Ergebnisse und Restrisiken in PRUEFUNG.md; keine übersprungenen Tests als bestanden ausgeben. Keine Bestellungen, Fertigungseinreichungen, externe Aufträge, Zahlungen oder Hardware-Inbetriebnahme.
