# Team 2 · U-Wert der Gebäudehülle

BFH Minor BXMid03 «Data Management und BIM», HS 2026/27.
**MVP v0.2** · Stand 01.12.2026 (v0.1 siehe unten)

## Problem und Zielgruppe
**Wer:** Informationsmanagement (BIM-Koordinator AN), zusammen mit der Bauphysik.
**Welche Entscheidung:** Haben alle Aussenwände im IFC-Modell einen U-Wert, und hält er den Grenzwert ein? Ja: Modell geht an die Bauphysik für den Energienachweis. Nein: Befund mit GlobalId an den Architekten.
**Wann:** Nach dem Upload des IFC auf die CDE, Meilenstein Ende Phase 32, vor der Baueingabe.

Heute kommt das IFC **ohne U-Werte**. Die Bauphysik fragt per Telefon oder Mail nach und rechnet von Hand in Excel (siehe Prozessmodell IST/SOLL in `workflow/`).
**Im Projekt konkret:** Im Modell `BIMcollab_Example_ARC.ifc` sind 70 Wände als Aussenwand markiert, keine hat einen U-Wert. 38 davon sind verdächtig; 23 heissen im Modell sogar «Foundation» bzw. «Foundation beam», sind also Fundamente. Allein die 22 «Limestone 100»-Fundamente machen 9.7 kW von 18.6 kW Transmissionswärmeverlust der Aussenwände aus. Ohne Prüfung geht dieser Fehler direkt in Energienachweis und Heizlast.
**Neu in v0.2:** Fehlt der U-Wert, berechnen wir ihn aus dem Wandaufbau der Bauphysik, schreiben ihn ins Modell und prüfen ihn mit IDS. So wird unser Soll-Prozess umgesetzt: **Bauphysik liefert Aufbau → U-Wert → Modell → IDS.**

## Input
- **IFC-Modell:** `models/BIMcollab_Example_ARC.ifc`, IFC2X3, Längen in mm, BIMcollab-Beispielmodell (Architektur), bereitgestellt von unserem Dozenten (siehe `models/README.md`). 171 Wände, davon 70 mit `IsExternal = TRUE`, keine mit U-Wert.
- **Wandaufbau:** `checks/aufbau.csv`, eine Zeile pro Schicht mit Dicke d, λ bzw. R und Quelle. **Status: alle Zeilen von uns geprüft.**
- **Regel/Anforderung:** `requirements/anforderung.md`, IDS `requirements/Team2_U-Wert_Aussenwand.ids` (wird vom Notebook erzeugt).

## Verarbeitung
- **Scope:** `IfcWall` mit `Pset_WallCommon.IsExternal = true` (70 Wände)
- **Berechnung:** U = 1 / (Rsi + Σ d/λ + Rse) nach **DIN EN ISO 6946:2018-03** (Gleichungen 1, 3, 4), Rsi = 0.13, Rse = 0.04 m²K/W (Tabelle 7); ruhende Luftschicht 0.18 (Tabelle 8); hinterlüftete Fassaden: äussere Schichten weglassen, Rse = 0.13 (6.9.4)
- **Wand und Fassade:** Eine Wand wird nur dann mit einer Fassade zusammen gerechnet, wenn beide im Modell als ein gemeinsamer Wandtyp vorliegen. Separat modellierte Bekleidungen («Facade plating», 5 Wände auf «03 Roof») werden nicht gerechnet und nicht mit der Wand dahinter kombiniert.
- **Luftschichten:** Die Öffnungsfläche steht nicht im Modell. Hinterlüftungen werden deshalb konservativ als stark belüftet angenommen (6.9.4), das ergibt den höheren U-Wert.
- **λ-Werte:** **DIN 4108-4:2020-11** (Tabellen 1 und 2), Dämmstoffe λB = λD × 1.03; Stahlbeton, Sperrholz und Kalkstein (Naturstein, weich, 1800 kg/m³, λ = 1.1) aus **DIN EN ISO 10456:2010-05** Tabelle 3.
- **Datenpfad:** U wird geschrieben nach `Pset_WallCommon.ThermalTransmittance`, Einheit W/(m²K), in eine **Kopie** des Modells
- **Regel:** U vorhanden und **≤ 0.28 W/(m²K)** (GModG Anlage 1 Nr. 1.1, Referenzgebäude Wohngebäude, zu § 15 Abs. 1)
- **Zusätzlich:** Hinweis bei verdächtigen Aussenwänden («internal» im Typnamen oder unter 15 cm dick) und Plausibilität Schichtdicken gegen Wanddicke im Modell

## Output
- `results/u_wert_aussenwaende.csv`: eine Zeile pro Aussenwand mit GlobalId, Objekt, Dicke, Ist-Wert (U berechnet), Soll-Wert, Ergebnis, Grund
- `results/u_wert_aussenwaende_negativfall.csv`: dasselbe für den Negativfall
- `requirements/Team2_U-Wert_Aussenwand.ids`: die Prüfregel, auch in IFC-Lite ladbar
- lokal (nicht im Repository, je ca. 18 MB): `BIMcollab_Example_ARC_mit_U.ifc` und `..._negativ.ifc`
- `results/befund_isexternal.csv`: Befund an den Architekten, 38 verdächtige Aussenwände mit GlobalId (23 Fundamente, 8 «internal», 7 zu dünn)
- `results/ifclite_gegenprobe_mit_U.png`, `results/ifclite_gegenprobe_negativ.png`: Gegenprobe in IFC-Lite

## Setup
- **Variante A (empfohlen): Google Colab im Browser**, nichts installieren, Google-Konto nötig
- **Variante B: lokal** mit Python 3.12 und `pip install ifcopenshell==0.9.0.post1 ifctester==0.9.0 pandas`
- Notebook: `checks/Team2_U-Wert_Berechnung.ipynb` (weitergeführt aus dem Starter-Notebook unseres Dozenten)

## Ausführen
```
Variante A (Colab):
1. checks/Team2_U-Wert_Berechnung.ipynb auf GitHub öffnen
2. Oben auf «In Colab öffnen» klicken
   Falls «Notebook nicht gefunden» erscheint (Team-Repo noch ohne Notebook, bis der Pull Request übernommen ist): direkt aus unserer Kopie öffnen,
   https://colab.research.google.com/github/puderzuckerimschnee-max/bxmid03-hs26-team-2/blob/main/checks/Team2_U-Wert_Berechnung.ipynb
3. Menü «Laufzeit» → «Alle ausführen» (beim ersten Mal «Trotzdem ausführen» bestätigen)
4. Modell und aufbau.csv werden automatisch von GitHub geladen
5. Ergebnis in Abschnitt 6 (pro Wand), 8 (IDS) und 9 (Negativfall) ablesen; Export der CSV in Abschnitt 11

Variante B (lokal):
1. Repository herunterladen und in den Ordner checks/ wechseln
2. jupyter notebook Team2_U-Wert_Berechnung.ipynb
3. «Run All»; Ergebnisse landen in results/ und requirements/

Gegenprobe in IFC-Lite (nur die Regel, ohne Berechnung):
requirements/Team2_U-Wert_Aussenwand.ids zusammen mit der erzeugten Kopie
BIMcollab_Example_ARC_mit_U.ifc laden: Analysieren → Datenvalidierung → IDS-Validierung → Validierung ausführen
```

## Testfälle
Gleiche Regel (IDS, Grenzwert 0.28), nur die Daten ändern sich. Lauf vom 01.12.2026 (IfcOpenShell 0.9.0.post1 (Colab)).

| Fall | Datei | Erwartet | Tatsächlich |
|---|---|---|---|
| Ausgangslage | `models/BIMcollab_Example_ARC.ifc` (ohne U) | 0 von 70 bestanden | 0 von 70 bestanden |
| positiv | Kopie mit U aus `aufbau.csv`; Wandtyp «Timberframe» U = 0.169 | Timberframe bestanden | 8 von 70 bestanden (alle 8 Timberframe-Wände) |
| negativ | gleiche Kopie, Timberframe mit 40 mm statt 140 mm Mineralwolle, U = 0.320 | Timberframe durchgefallen | 0 von 70 bestanden |

**Gegenprobe IFC-Lite 7.5.0 (02.12.2026):** gleiches Ergebnis wie das Notebook, Kopie mit U 8 von 70, Negativ-Kopie 0 von 70. Belege: `results/README.md`.

Ergebnis pro Wandtyp (positiver Fall):
Facade plating wird nicht gerechnet (separates Fassadenelement).
In der IDS-Prüfung fallen 62 Wände durch: 57 mit zu hohem U und die 5 «Facade plating» ohne U-Wert (die IDS verlangt bei jeder Aussenwand einen U-Wert).

| Wandtyp | Anzahl | U [W/(m²K)] | Ergebnis |
|---|---|---|---|
| Timberframe internal wall - limestone | 8 | 0.169 | bestanden |
| Cavity wall masonry-limestone | 26 | 0.299 | durchgefallen |
| Exterior wall, masonry + insulation 240mm | 2 | 0.308 | durchgefallen |
| pl-iso-hsb 10-38-140-12 200 | 4 | 0.655 | durchgefallen |
| Facade plating | 5 | | nicht gerechnet |
| Reinforced concrete (LB) | 1 | 3.022 | durchgefallen |
| Stone - brick | 2 | 3.408 | durchgefallen |
| Limestone 100 | 22 | 3.833 | durchgefallen |

Die Rechnung **aller 8 Wandtypen**, Schicht für Schicht mit Quelle: `results/rechnungen_wandtypen.md`.

### Handrechnung (Kontrolle des Codes)
Wandtyp «Timberframe internal wall - limestone», von innen nach aussen:

| Schicht | d [m] | λ [W/(m·K)] | R [m²K/W] | Quelle |
|---|---|---|---|---|
| Rsi | | | 0.130 | DIN EN ISO 6946 |
| Kalkstein, weich, 1800 kg/m³ | 0.100 | 1.1 | 0.091 |DIN EN ISO 10456 Tab. 3 |
| EPS, λD 0.035 | 0.060 | 0.036 | 1.667 | DIN 4108-4 Tab. 2 Z. 5.2 |
| Folie | 0 | | 0.000 | vernachlässigt |
| Mineralwolle, λD 0.035 | 0.140 | 0.036 | 3.889 | DIN 4108-4 Tab. 2 Z. 5.1 |
| Hinterlüftung + Holzschalung | | | nicht gerechnet | DIN EN ISO 6946, stark belüftet |
| Rse (= Rsi) | | | 0.130 | DIN EN ISO 6946 |
| **Summe** | | | **5.907** | |

U = 1 / 5.907 = **0.169 W/(m²K)** ≤ 0.28 → bestanden. Das Notebook rechnet denselben Wert (Abschnitt 5, «Handrechnung als Kontrolle»).
Zweite Kontrolle: Wandtyp «Cavity wall masonry-limestone» (26 Wände), von innen nach aussen:

| Schicht | d [m] | λ [W/(m·K)] | R [m²K/W] | Quelle |
|---|---|---|---|---|
| Rsi | | | 0.130 | DIN EN ISO 6946, Tab. 7 |
| Kalkstein, weich, 1800 kg/m³ | 0.100 | 1.1 | 0.091 | DIN EN ISO 10456 Tab. 3 |
| EPS, λD 0.035 | 0.100 | 0.036 | 2.778 | DIN 4108-4 Tab. 2 Z. 5.2 |
| Luftschicht 40 mm, ruhend | 0.040 | | 0.180 | DIN EN ISO 6946, 6.9.2 und Tab. 8 |
| Vormauerziegel, 1800 kg/m³ | 0.100 | 0.81 | 0.123 | DIN 4108-4 Tab. 1 Z. 4.1.1 |
| Rse | | | 0.040 | DIN EN ISO 6946, Tab. 7 |
| **Summe** | **0.340** | | **3.342** | |

U = 1 / 3.342 = **0.299 W/(m²K)**, gerundet 0.30 > 0.28 → durchgefallen. Das Notebook rechnet denselben Wert (Abschnitt 6).

### Bezug zu unserer Heizlast-Doku (DIN EN 12831)
Mit den berechneten U-Werten rechnet das Notebook wie in unserer Projektarbeit Φ_T = A × (U + ΔU_TB) × f_x × Δθ für jede Aussenwand (ΔU_TB = 0.10, f_x = 1.0, Δθ = 32 K, A = Netto-Wandfläche aus dem Modell): **Φ_T der Aussenwände ≈ 18.6 kW** bei 726 m² Wandfläche. Davon fallen 9.7 kW auf die 22 verdächtigen «Limestone 100»-Wände: Ein falsches `IsExternal` verfälscht also auch die Heizlast.

## Grenzen und offene Punkte
- **Schichtdicken und Reihenfolge sind Annahmen.** Im IFC hängen die Materialien als `IfcMaterialList` an der Wand, also ohne Dicken. Die Reihenfolge in `aufbau.csv` entspricht der Reihenfolge dieser Materialliste; IFC legt aber nicht fest, dass diese der Schichtfolge entspricht. Bei 6 Cavity walls und 2 pl-iso-hsb ist die Liste umgekehrt, was den U-Wert nicht ändert (keine stark belüftete Schicht). Die Schichtdicken sind so angenommen, dass sie die Wanddicke im Modell ergeben. Die Dämmstoffe sind als EPS bzw. Mineralwolle mit λD 0.035 angenommen. Mit einem besseren Dämmstoff (z.B. λ = 0.024 statt 0.036) ergäbe die Cavity wall U = 0.21 und würde bestehen.
- **Luftschicht im Kavitätsmauerwerk:** gilt nach DIN EN ISO 6946, 6.9.2 Anmerkung, als ruhend (offene Stossfugen sind keine Lüftungsöffnungen).
- **Homogene Schichten (mit Absprache):** Alle Schichten werden als homogen gerechnet, Holzständer in den Dämmschichten (Timberframe, pl-iso-hsb) werden nicht berücksichtigt. Das Modell enthält ohnehin keine Ständeranteile. Eine genauere Berechnung wäre nach DIN EN ISO 6946, 6.7.2 (inhomogene Schicht) möglich, ist aber nicht Teil des MVP. Folge: Bei der Timberframe-Wand ist U etwas zu günstig.
- **38 von 70 Aussenwänden sind verdächtig** (22 × «Limestone 100» mit 100 mm, 1 × «Foundation beam» aus Stahlbeton, 8 × «Timberframe *internal* wall», 5 × 50 mm «Facade plating», 2 × 100 mm Ziegel). Hier muss der Architekt `IsExternal` bzw. die Modellierung klären.
- **Grenzwert 0.28** ist der Referenzwert des GModG für den Neubau-Nachweis, kein fester Höchstwert pro Bauteil. Wir nutzen ihn bewusst als Prüfwert (Entscheid vom 30.11.2026).
- Der U-Wert ohne Wärmebrücken wird geprüft; ΔU_TB (0.10) geht nur in die Heizlast ein.
- Lokal getestet mit IfcOpenShell 0.9.0 und ifctester aus dem IfcOpenShell-Repository; in Colab läuft die im Notebook angegebene Version 0.9.0.post1.
- Nur Wände; Dach, Boden, Fenster fehlen noch. BCF-Befund noch nicht automatisiert.

## MVP v0.1 (Einstieg, weiterhin gültig)
Prüfung «U-Wert vorhanden» mit IFC-Lite 5.3.1 im Browser an einer Testwand: `models/Team2_Wand_U_ok.ifc` (U = 0.15) → 1 passed, `models/Team2_Wand_ohne_U.ifc` (ohne U) → 1 failed, Regel `requirements/Team2_U-Wert.ids` bzw. `Team2_U-Wert.yaml`. Details in `results/README.md`.

## Arbeitsplan bis Dezember

Stand nach dem Zwischenpitch (17.11.2026). Seither erledigt: Repo bereinigt, Entscheid homogene Schichten (Absprache mit Dozent), Problem im Projektkontext konkretisiert, `aufbau.csv` geprüft (30.11.), Grenzwert entschieden (GModG Anlage 1 Nr. 1.1), Notebook neu gelaufen (Lauf 01.12.2026, 0 / 8 / 0 von 70), Gegenprobe IFC-Lite mit beiden Kopien (02.12.2026), Befund an den Architekten, zweite Handrechnung.

| Woche | Aufgabe | Wer | Ergebnis (prüfbar) |
|---|---|---|---|
| KW 49 (30.11. bis 06.12.) | `aufbau.csv` prüfen: jede Zeile Quelle kontrollieren, `Status` auf `geprüft` | Felix und Lilly | ✓ erledigt 30.11., alle 23 Zeilen geprüft |
| KW 49 | Dämmstoff «Insulation - plastic hard» festlegen (EPS, XPS oder PIR) und begründen | Lilly | ✓ erledigt (EPS, λD 0.035), Entscheid in `anforderung.md` |
| KW 49 | Grenzwert klären: GEG Anlage 1 (Referenzwert) oder Anlage 7 (Höchstwert). Grenzwert GModG Anlage 1 Nr. 1.1 eintragen | Felix | ✓ erledigt, Entscheid in `anforderung.md` |
| KW 50 (07.12. bis 13.12.) | Notebook neu laufen lassen, falls sich Aufbau oder Grenzwert ändern | | `results/` aktuell, Lauf datiert |
| KW 50 | Gegenprobe IFC-Lite mit `..._mit_U.ifc` (erwartet 8 von 70) und `..._negativ.ifc` (erwartet 0 von 70) | Felix | ✓ erledigt 02.12.2026: 8 von 70 und 0 von 70, Belege in `results/` |
| KW 50 | Befund an den Architekten: 38 verdächtige Aussenwände, davon 23 Fundamente, mit GlobalId | Lilly | ✓ erledigt, `results/befund_isexternal.csv` |
| KW 50 | Zweite Handrechnung (Cavity wall) im README ergänzen | Lilly | ✓ erledigt, Tabelle im README |
| KW 51 (14.12. bis 20.12.) | Poster erstellen | Lilly und Felix | ✓ erledigt `poster/Poster_03.12_FelixundLilly.pdf`|
| KW 51 | Schlusspitch auf 8 Minuten kürzen und einmal mit Stoppuhr proben | Lilly und Felix | Probe ≤ 8 min |
| KW 51 | `KI_USAGE.md` und `PROJEKTSTAND.md` nachführen, Pull Request ans Team-Repo | | PR offen |

**Ausserhalb des MVP (Ausblick):** Dach, Boden, Fenster; BCF-Befund automatisch erzeugen.

## Team
Wer hat was beigetragen? 
| Person | Beitrag |
|---|---|
| Felix | Notebook, IDS, Gegenprobe IFC-Lite|
| Lilly| aufbau.csv, Normwerte, Prozessmodell, Pitch |

Beim Erstellen hat uns KI geholfen, siehe `KI_USAGE.md`.
