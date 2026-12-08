# Ergebnisse

## MVP v0.2 (Lauf 01.12.2026)

**Lauf:** `checks/Team2_U-Wert_Berechnung.ipynb` in Colab, IfcOpenShell 0.9.0.post1, ifctester 0.9.0; Modell `models/BIMcollab_Example_ARC.ifc`, Aufbau `checks/aufbau.csv` (alle Zeilen geprüft am 30.11.2026), Regel `requirements/Team2_U-Wert_Aussenwand.ids` (U ≤ 0.28 W/(m²K), GModG Anlage 1 Nr. 1.1)

| Datei | Inhalt |
|---|---|
| `u_wert_aussenwaende.csv` | 70 Aussenwände: GlobalId, Objekt, Dicke, Ist-Wert U, Soll, Ergebnis, Grund |
| `u_wert_aussenwaende_negativfall.csv` | dasselbe, Timberframe mit 40 mm statt 140 mm Mineralwolle |
| `rechnungen_wandtypen.md` | U-Wert-Rechnung aller 8 Wandtypen Schicht für Schicht, mit Quellen und Negativfall |
| `befund_isexternal.csv` | Befund an den Architekten: 38 verdächtige Aussenwände mit GlobalId (23 Fundamente, 8 «internal» im Typnamen, 7 zu dünn) |
| `ifclite_bericht_original.html` | IFC-Lite-Bericht zum Original ohne U-Werte |
| `ifclite_gegenprobe_mit_U.png` | Screenshot IFC-Lite, Kopie mit U-Werten |
| `ifclite_gegenprobe_negativ.png` | Screenshot IFC-Lite, Negativ-Kopie |

| Fall | IDS-Ergebnis (ifctester) |
|---|---|
| Original ohne U-Werte | 0 von 70 bestanden |
| positiv: U aus Aufbau | 8 von 70 bestanden (alle Timberframe, U = 0.169) |
| negativ: dünnere Dämmung | 0 von 70 bestanden (Timberframe U = 0.320) |

**Warum 62 und nicht 57 durchgefallen?** Die 5 Wände «Facade plating» werden bewusst nicht gerechnet (separates Fassadenelement) und bekommen darum keinen U-Wert. Die IDS verlangt einen U-Wert bei jeder Aussenwand, deshalb fallen sie in der Prüfung ebenfalls durch: 57 mit zu hohem U plus 5 ohne U ergibt 62.

### Gegenprobe in IFC-Lite

Gleiche Regel `requirements/Team2_U-Wert_Aussenwand.ids` in IFC-Lite (Analysieren → Datenvalidierung → IDS-Validierung) auf alle drei Modelle angewendet.

| Modell | Datum | IFC-Lite | geprüft | bestanden | nicht bestanden | Notebook (ifctester) | gleich? |
|---|---|---|---|---|---|---|---|
| Original `models/BIMcollab_Example_ARC.ifc` | 03.11.2026 | 5.3.1 | 70 | 0 | 70 | 0 von 70 | ja |
| Kopie mit U `BIMcollab_Example_ARC_mit_U.ifc` | 02.12.2026 | 7.5.0 | 70 | 8 | 62 | 8 von 70 | ja |
| Negativ-Kopie `BIMcollab_Example_ARC_mit_U_negativ.ifc` | 02.12.2026 | 7.5.0 | 70 | 0 | 70 | 0 von 70 | ja |

- Original: Grund bei allen 70 «Property "ThermalTransmittance" not found in "Pset_WallCommon"». Bericht: `ifclite_bericht_original.html`
- Kopie mit U: «8/70 Prüfungen bestanden (11 %)». Screenshot: `ifclite_gegenprobe_mit_U.png`
- Negativ-Kopie: «0/70 Prüfungen bestanden (0 %)». Screenshot: `ifclite_gegenprobe_negativ.png`
- Bildschirmaufnahme beider Läufe: `poster/Gegenprobe_IFC-Lite_Poster_kurz.mp4`

**Fazit:** IFC-Lite und Notebook kommen in allen drei Fällen auf dasselbe Ergebnis. Die Kopien mit U-Werten liegen nicht im Repository (je ca. 18 MB), sie werden vom Notebook erzeugt und in Colab heruntergeladen.

## MVP v0.1 (02.11.2026)

| Datei | Inhalt |
|---|---|
| `ergebnis.csv` | Ergebnis beider Testfälle (GlobalId, Objekt, Ist-Wert, Soll-Wert, Ergebnis, Grund) |

**Lauf:** IFC-Lite 5.3.1, 02.11.2026, Analyze → Data validation → IDS validation,
Regel `requirements/Team2_U-Wert.ids` («Aussenwände U-Wert»)

| Fall | IFC-Lite zeigt |
|---|---|
| positiv (`Team2_Wand_U_ok.ifc`) | 1 entity · 1 passed · 0 failed · 1/1 checks passed (100%) |
| negativ (`Team2_Wand_ohne_U.ifc`) | 1 entity · 0 passed · 1 failed · 0/1 checks passed (0%) · Property "Pset_WallCommon.ThermalTransmittance" must exist |

In beiden Fällen ist es dieselbe Wand: `Wall #1`, IfcWall, GlobalId `2ucZRLBGP4uxZW$9i1VAZ8`.
