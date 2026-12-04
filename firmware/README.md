# Firmware — Verhaltensentwurf

Noch kein Code und keine Tests ausgeführt. V1 ohne Bussoftware. C++11 portable Core wie DLM F2 bevorzugt; tatsächlicher AVR-Build und Timing entscheiden. Keine Heap-Allokation, keine blockierenden Delay-Schleifen, feste Speichergrößen. Hardwareadapter und Core trennen.

## Pro Kanal

Entprellter Button, entprellter Wahlschalter, aktueller Modus, Ausgangszustand, Latch, Pulsdeadline, Boot-/Freigabestatus. Beide Kanäle in einem gemeinsamen Zeitschritt verarbeiten, anschließend Ausgänge und LEDs aktualisieren. Kandidat 1 ms Input-Scan, 5 ms stabile Button-Entprellung, 10 ms stabiler Schaltercode, 5 ms TRIG-Puls. Alle Zeiten Vorschläge; echte Mikroschalter und gewünschtes Ansprechverhalten messen. Zeitbasis monoton, uint32_t und wraparound-sichere Differenzen; maximaler Zeithorizont kleiner als halber Wertebereich.

- Reset: Ausgänge LOW sobald GPIO sicher initialisiert; Hardware muss Zustand während Reset separat sicherstellen. Keine Events aus einem beim Boot gehaltenen Taster. Jeder Kanal wird erst nach gültigem Modus und stabil losgelassenem Button scharf.
- GATE: Ausgang folgt nach Freigabe dem stabilen Button.
- TRIG: steigende logische Press-Flanke startet Deadline jetzt+5 ms; Release beendet Puls nicht. Weiterer gültiger Press während Puls verlängert bis jetzt+5 ms (Vorschlag). Keine künstliche Wiederholung beim Halten.
- LATCH: Press toggelt Zustand, Release wirkungslos.
- Moduswechsel: alten Puls und Latch löschen; Wechselereignis hat Vorrang vor gleichzeitigem Button-Press, kein künstlicher Trigger/Toggle. GATE folgt stabilem Button nach abgeschlossenem Wechsel, sofern Boot-Freigabe erfolgt. Ungültiger stabiler Schaltercode: LOW, kein Event; auf gültigen Code und Freigabe warten.
- Deadline: fälliger Puls endet beim nächsten Service; Timingfehler protokollieren, keine verspäteten Pulse nachspielen. Status-LED folgt lokalem Ausgang.

## Testvektoren vor AVR-Integration

| Test | Erwartung |
|---|---|
| Boot frei/gehalten; Brownout/Reset | Kein unbeabsichtigter Puls/Latch; Freigabe nötig |
| GATE Press, Hold, Release | HIGH nur stabil gedrückt |
| TRIG Press und Hold | Genau ein 5-ms-Puls |
| TRIG Release vor Deadline | Puls bleibt bis Deadline |
| TRIG Retrigger (Core-Vektor) | Deadline verlängert, keine blockierende Verarbeitung |
| LATCH drei Presses | HIGH, LOW, HIGH |
| Mechanisches Prellen | Ein gültiges Ereignis |
| Jeder Moduswechsel bei gehaltenem/freiem Taster | Alte Zustände gelöscht; nur GATE darf nach Wechsel Zustand abbilden |
| Ungültiger Schaltercode | LOW, keine künstlichen Events |
| Beide Buttons gleichzeitig, unterschiedliche Modi | Kein Übersprechen |
| Timerwrap während Entprellung/Puls | Korrekte Dauer |
| Nicht bestückter Link / fehlender Host | Unveränderte lokale Funktion |
| Später: UART-Last, CRC-/Timeoutfehler, Queue voll | Keine blockierenden lokalen Aktionen oder hängenden Host-Zustände |

## Spätere Expander-Firmware

PULSE fragt MANUAL ab (1 Mbit/s UART 8N1), MANUAL antwortet nur adressiert. Beide stabilen Press-/Release-Ereignisse in begrenzter Queue mit Sequenznummer; zusätzlich kompletter Zustand beider Buttons, Modi, Ausgänge und Overflow-Flag. Host erkennt Verluste und resynchronisiert Zustand. Zeitstempel-/Clock-Bezug, Adressierung, CRC, Retry/Deduplizierung, Version, Timeout und Discovery mit PULSE/Modular Link festlegen. Bei Busausfall lokale Logik niemals anhalten; Host darf keine hängenden Fills/Gates erzeugen. SYNC nur Eingang, in V1 unbenutzt. Keine Protokollentscheidung ohne gemeinsame Schnittstellenprüfung.

AVR-Integration: Timerbudget, GPIO-Boot, UART bei 16 MHz (1 Mbit/s nominell exakt in geeignetem USART-Modus), DE bis TX-Complete, ISR-Last, Watchdog/BOD, Flash/SRAM/Stack und Messungen. 32 KiB Flash, 2 KiB SRAM, 1 KiB EEPROM sind Kapazitäten, keine gemessenen Budgets; mechanische Schalter brauchen keine Mode-Persistenz.
