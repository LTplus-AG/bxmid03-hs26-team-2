# Projektstand Team 2 · U-Wert der Gebäudehülle

BFH Minor BXMid03 «Data Management und BIM», HS 2026/27
Stand: **08.12.2026** 

Diese Datei beantwortet drei Fragen: **Wo stehen wir? Was liegt wo? Was ist noch offen?**

---
## 1. Worum es geht (in 3 Sätzen)

Die Bauphysik braucht für den Energienachweis die U-Werte der Aussenwände. Heute fehlen sie im IFC-Modell, darum wird per Telefon nachgefragt und in Excel gerechnet.
Unser MVP berechnet den U-Wert aus dem Wandaufbau, schreibt ihn ins Modell und prüft ihn automatisch mit einer IDS-Regel.

**Soll-Prozess:** Bauphysik liefert Aufbau → U-Wert → Modell → IDS-Prüfung

---

## 2. Wo stehen wir? (Zeitachse)

| Datum | Meilenstein | Was wir abgegeben bzw. gemacht haben | Status |
|---|---|---|---|
| 12.10.2026 | AIA-BEP-Matrix | Matrix und IDS «Wandmengen» (andere Fragestellung, Kostenplanung) | abgegeben |
| 19.10.2026 | Prozessmodell | IST/SOLL-Prozess U-Wert (`workflow/Team_2_U-Wert_Prozess_Ist_Soll.drawio.pdf`) | abgegeben |
| 27.10.2026 | Kurs Automatisierung I | Auftrag MVP v0.1, Team-Repository | erledigt |
| 02.11.2026 | **MVP v0.1** | Prüfung «U-Wert vorhanden» mit IFC-Lite an einer Testwand, positiv und negativ | in unserer Kopie; Abgabe auf Moodle: _bitte bestätigen_ |
| 03.11.2026 | Feedback Dozent | Starter-Notebook und echtes Modell `BIMcollab_Example_ARC.ifc` per Pull Request in unsere Kopie, Vorschlag zur Vertiefung | übernommen |
| 03.11.2026 | **MVP v0.2** | U-Wert aus Aufbau berechnen, ins Modell schreiben, IDS ≤ 0.28, Negativfall, Heizlast-Bezug | erledigt, `aufbau.csv` am 30.11. geprüft |
| 17.11.2026 | **Zwischenpitch** | 8.5/10, Note 5.3; Feedback: Problem und Zielgruppe konkreter, Arbeitsplan bis Dezember, Umgang mit inhomogenen Schichten, 8 Minuten | erledigt |
| 28.11.2026 | Überarbeitung nach Feedback | Repo bereinigt, Notebook mit Ausgaben, homogene Schichten (Absprache mit Dozent), Problem konkretisiert, Arbeitsplan im README | erledigt |
| 30.11.2026 | Prüfung `aufbau.csv` | alle Zeilen geprüft; Kalkstein statt Kalksandstein; Facade plating wird nicht gerechnet; Grenzwert nach GModG bestätigt | erledigt |
| 01.12.2026 | Notebook-Lauf | Lauf mit geprüftem Aufbau: 0 / 8 / 0 von 70 | erledigt |
| 02.12.2026 | Gegenprobe IFC-Lite | Kopie mit U 8 von 70, Negativ-Kopie 0 von 70, gleich wie Notebook | erledigt |
| _offen_ | Peer-Audit / nächste Abgabe | _Datum eintragen_ | _offen_ |

---

## 3. Was liegt wo?

```
README.md                    Hauptbeschreibung MVP (Problem, Input, Verarbeitung, Output, Ausführen, Testfälle)
PROJEKTSTAND.md              diese Datei: Stand, Ablage, offene Punkte
KI_USAGE.md                  wo und wie wir KI eingesetzt haben

checks/
  Team2_U-Wert_Berechnung.ipynb   MVP v0.2: unser Notebook (in Colab ausführen)
  aufbau.csv                      Wandaufbau pro Wandtyp: d, λ, Quelle, Status  ← HIER arbeiten wir
  Team2_U-Wert_Starter.ipynb      Vorlage unseres Dozenten (nicht verändern)

models/
  BIMcollab_Example_ARC.ifc       echtes Architekturmodell, 70 Aussenwände, ohne U-Werte (v0.2)
  Team2_Wand_U_ok.ifc             Testwand mit U = 0.15 (v0.1, positiv)
  Team2_Wand_ohne_U.ifc           Testwand ohne U (v0.1, negativ)

requirements/
  anforderung.md                  Anforderung, Normen und Quellen
  Team2_U-Wert_Aussenwand.ids     Regel v0.2: Aussenwand, U ≤ 0.28 (vom Notebook erzeugt)
  Team2_U-Wert.ids / .yaml        Regel v0.1: U vorhanden (YAML nach Vorlage Dozent)

results/
  u_wert_aussenwaende.csv         Ergebnis v0.2 pro Wand
  u_wert_aussenwaende_negativfall.csv
  rechnungen_wandtypen.md         Rechnung aller 8 Wandtypen mit Quellen
  befund_isexternal.csv           Befund an den Architekten: 38 verdächtige Aussenwände
  ifclite_bericht_original.html   IFC-Lite-Bericht Original (0 von 70)
  ifclite_gegenprobe_*.png        Screenshots Gegenprobe IFC-Lite (8 von 70, 0 von 70)
  ergebnis.csv                    Ergebnis v0.1
  README.md                       Übersicht aller Läufe

workflow/
  prozess.md                      wo das MVP im Soll-Prozess steht
  pruefablauf.md                  Prüfablauf Schritt für Schritt: Modell → Aufbau → U-Wert → IDS
  Team_2_U-Wert_Prozess_Ist_Soll.drawio(.pdf)   Abgabe 19.10.

poster/
  Team2_Pitch_Felix_Lilly.pdf     Folien Zwischenpitch
  Auf_einem_Blick.mp4             Kurzvideo Übersicht
  Gegenprobe_IFC-Lite_Poster_kurz.mp4   Bildschirmaufnahme Gegenprobe
                                   Poster_03.12_FelixundLilly.pdf  digitales Poster
```

**Wo liegt was online?**

| Was | Adresse |
|---|---|
| Team-Repository (offiziell, Abgabe-Link) | https://github.com/LTplus-AG/bxmid03-hs26-team-2 |
| unsere Kopie (hier arbeiten wir, weil wir im Team-Repo keine Schreibrechte haben) | https://github.com/puderzuckerimschnee-max/bxmid03-hs26-team-2 |
| Kursmaterial | https://github.com/LTplus-AG/bxmid03-hs26 |
| IFC-Lite (Prüfung im Browser) | https://www.ifclite.com |

---

## 4. Wie arbeiten wir? (Kurzanleitung)

**Notebook laufen lassen**
1. In unserer Kopie `checks/Team2_U-Wert_Berechnung.ipynb` öffnen
2. «In Colab öffnen» → «Laufzeit» → «Alle ausführen»
3. Ergebnis steht unten in Abschnitt 11

**Wandaufbau ändern**
1. `checks/aufbau.csv` herunterladen und in Excel öffnen (Trennzeichen Semikolon)
2. Werte prüfen oder ändern, jede Zahl mit Quelle, Spalte `Status` auf `geprüft`
3. Als CSV (UTF-8) speichern, im Ordner `checks` hochladen, Notebook neu laufen lassen

**Dateien hochladen**
- Immer zuerst in den richtigen Ordner klicken, dann «Add file → Upload files», dann «Commit changes»
- Nie mehrere Ordner auf einmal hineinziehen (der Browser löst die Ordner auf)
- Zum Schluss Pull Request an das Team-Repo: «Contribute → Open pull request»

**Regel: Daten ändern, Regel beibehalten.** Fällt eine Wand durch, wird der Aufbau oder das Modell korrigiert, nicht der Grenzwert.

---

## 5. Aktuelles Ergebnis (MVP v0.2, Lauf 01.12.2026)

| Fall | IDS-Ergebnis |
|---|---|
| Modell ohne U-Werte | 0 von 70 bestanden |
| positiv: U aus `aufbau.csv` | 8 von 70 bestanden (Timberframe, U = 0.169) |
| negativ: Timberframe mit 40 mm statt 140 mm Mineralwolle | 0 von 70 bestanden (U = 0.320) |

Grenzwert: U ≤ 0.28 W/(m²K), GModG Anlage 1 Nr. 1.1 (Referenzgebäude Wohngebäude, zu § 15 Abs. 1). Berechnung nach DIN EN ISO 6946, λ nach DIN 4108-4:2020-11 und DIN EN ISO 10456:2010-05.
Heizlast-Bezug (DIN EN 12831, wie in unserer Projektarbeit 2025): Φ_T der Aussenwände ca. 18.6 kW.
Gegenprobe IFC-Lite 7.5.0 (02.12.2026): gleiche Ergebnisse wie das Notebook (8 von 70 bzw. 0 von 70), Belege in `results/README.md`.

---

## 6. Entscheidungen, die wir getroffen haben

| Datum | Entscheidung | Warum |
|---|---|---|
| 01.11. | Prüfung mit IFC-Lite statt eigenem Python-Skript (v0.1) | passt zu unserem Wissensstand, im Kurs gezeigt |
| 02.11. | Regel v0.1 nach YAML-Vorlage des Dozenten, nur «U vorhanden» | die Vorlage kennt kein Wort für Grenzwerte |
| 02.11. | Negativfall v0.1 = Wand ohne U-Wert | genau unsere Schwachstelle im IST-Prozess |
| 03.11. | v0.2 mit dem Notebook des Dozenten weiterführen | U-Wert kann automatisch ins Modell geschrieben werden |
| 03.11. | Normbasis Deutschland (DIN, GEG, heute GModG) | passt zu unserer Heizlast-Projektarbeit nach DIN EN 12831 |
| 03.11. | Aufbau als Vorschlag von KI, wir prüfen | Modell hat keine Schichtdicken und keine λ-Werte |
| 28.11. | Nur homogene Schichten, Holzständer nicht gerechnet | Absprache mit Dozent; Modell enthält keine Ständeranteile |
| 30.11. | «Limestone» = Kalkstein (Naturstein), weich, 1800 kg/m³, λ = 1.1 (DIN EN ISO 10456 Tab. 3) | Materialname im Modell; Kalkstein fehlt in DIN 4108-4 |
| 30.11. | Wand und Fassade nur zusammen rechnen, wenn sie im Modell ein gemeinsamer Wandtyp sind; «Facade plating» wird nicht gerechnet | wir prüfen nur, was im Modell vorliegt |
| 30.11. | Hinterlüftungen konservativ als stark belüftet | Öffnungsfläche steht nicht im Modell; ergibt den höheren U-Wert |
| 30.11. | Grenzwert GModG Anlage 1 Nr. 1.1 (Referenzwert 0.28) | GEG wurde zum GModG; Wert nachgelesen |
| 30.11. | Schichtreihenfolge = Reihenfolge der `IfcMaterialList` im IFC | Modell liefert keine Schichtdicken und keinen Schichtaufbau |
| 01.12. | Dämmstoff «plastic hard» = EPS, λD 0.035 (Annahme) | kein Produkt im Modell; nicht ergebnisgetrieben wählen; Produkt von Bauphysik einfordern |

---

## 7. Offene Punkte (To-do)

| # | Aufgabe | Wer | Bis | Erledigt |
|---|---|---|---|---|
| 1 | `aufbau.csv` prüfen: Quellen öffnen, Werte kontrollieren, `Status` auf `geprüft` | _Lilly_ | 30.11 | ☑ |
| 2 | Klären: Welcher Dämmstoff ist «Insulation - plastic hard» (EPS, XPS, PIR)? | _Lilly_ | | ☑ |
| 3 | λ für Stahlbeton und Sperrholz in DIN EN ISO 10456 nachschlagen |_Lilly_ | 03.11. | ☑ (2.3 und 0.13 bestätigt) |
| 4 | Grenzwert 0.28 selbst in GEG Anlage 1 nachlesen; Anlage 1 oder Anlage 7? | _Felix_ | 30.11.2026| ☑ GModG Anlage 1 Nr. 1.1 |
| 5 | Luftschicht Kavitätsmauerwerk: ruhend oder belüftet? | | 03.11. | ☑ ruhend (DIN EN ISO 6946, 6.9.2 Anmerkung) |
| 5b | Holzständer als inhomogene Schicht rechnen (DIN EN ISO 6946, 6.7.2)? Entscheid: nein, homogene Schichten (Absprache mit Dozent) | _Lilly_ |28.11.26 | ☑ |
| 5c | Alle Normwerte im Original nachlesen (DIN EN ISO 6946, DIN 4108-4, DIN EN ISO 10456) |_Lilly_ | 03.11. | ☑ |
| 6 | Eine Wand selbst von Hand nachrechnen (z.B. Cavity wall) und im README ergänzen | _Lilly_ | 28.11.26| ☑ |
| 7 | 38 verdächtige Aussenwände: Befund für den Architekten formulieren (`IsExternal`) | _Lilly_ | 28.11.26| ☑ |
| 8 | `KI_USAGE.md` korrigieren («Grenzwerte selber ausgedacht» stimmt nicht mehr) und ergänzen | _Felix_ | | ☑ |
| 9 | Notebook selbst einmal in Colab laufen lassen und Ergebnis vergleichen | _Lilly_ | | ☑ |
| 10 | Dateien v0.2 in unsere Kopie hochladen und Pull Request an das Team-Repo | _Lilly_ | 08.12.26 | ☑ PR offen |
| 10b | GitHub-Kopie aufräumen: eine Ordnerstruktur wie Vorlage, keine Versionsordner, keine leeren Platzhalterdateien | _Lilly_ | 28.11.26| ☑ |
| 10c | Gegenprobe IFC-Lite mit `BIMcollab_Example_ARC_mit_U.ifc` (erwartet 8 von 70) und `..._negativ.ifc` (erwartet 0 von 70), Berichte in `results/` | _Felix_ | 02.12.26 | ☑ 8 von 70 und 0 von 70 |
| 11 | Ausblick: Dach, Boden, Fenster; BCF-Befund automatisch erzeugen | | | ☐ |
| 12 | Notebook anpassen: «Facade plating» (Status «nicht gerechnet») überspringen, Handrechnung Abschnitt 5 auf Kalkstein | _Lilly_ |30.11.26 | ☑ |
| 13 | Notebook neu laufen lassen; README, `results/` und Abschnitt 5 dieser Datei nachführen | _Lilly_ | | ☑ |
| 14 | `requirements/anforderung.md`: Grenzwert GModG Anlage 1 Nr. 1.1 eintragen | _Felix_ | 30.11.26| ☑ |
| 15 | `KI_USAGE.md`: KI-Hilfe vom 30.11. ergänzen (Prüfung aufbau.csv, IFC-Auswertung, README) | _Felix_ | 08.12.26 | ☑ |

---

## 8. Begriffe kurz erklärt

| Begriff | Bedeutung |
|---|---|
| **IFC** | offenes Dateiformat für BIM-Modelle |
| **IDS** | Datei mit Prüfregeln für IFC-Modelle («Information Delivery Specification») |
| **Pset / Property** | Eigenschaftensatz bzw. Eigenschaft eines Bauteils, z.B. `Pset_WallCommon.ThermalTransmittance` = U-Wert |
| **GlobalId** | eindeutige Kennung eines Bauteils, damit man es im Viewer wiederfindet |
| **U-Wert** | Wärmedurchgangskoeffizient in W/(m²K), je kleiner desto besser gedämmt |
| **λ (Lambda)** | Wärmeleitfähigkeit eines Baustoffs in W/(m·K) |
| **Rsi / Rse** | Wärmeübergangswiderstand innen / aussen |
| **Fork / Kopie** | unsere eigene Kopie des Team-Repos auf GitHub |
| **Commit** | gespeicherte Änderung auf GitHub |
| **Pull Request** | Vorschlag, unsere Änderungen ins Team-Repo zu übernehmen |
| **Colab** | Google-Dienst, um Notebooks im Browser auszuführen |

---

## 9. Änderungsprotokoll dieser Datei

| Datum | Wer | Was |
|---|---|---|
| 03.11.2026 | _Name_ | Datei angelegt |
| 03.11.2026 | _Name_ | Normwerte im Original geprüft, To-do 3, 5, 5c erledigt, 5b neu |
| 11.11.2026 | _Name_ | Gegenprobe IFC-Lite am Original (70 geprüft, 0 bestanden, gleich wie ifctester); To-do 10b bis 10d neu |
| 28.11.2026 | _Name_ | Zwischenpitch und Feedback eingetragen, To-do 5b, 9, 10b erledigt, Entscheid homogene Schichten |
| 30.11.2026 | Lilly | `aufbau.csv` geprüft (To-do 1), To-do 4 abgeschlossen (GModG), Entscheide vom 30.11. eingetragen, To-do 12 bis 15 neu |
| 01.12.2026 | Lilly | Notebook neu gelaufen (0 / 8 / 0 von 70), Ergebnisse und Doku aktualisiert, To-do 12 bis 14 erledigt |
| 08.12.2026 | Lilly | Gegenprobe IFC-Lite dokumentiert (To-do 10c), `KI_USAGE.md` ergänzt (To-do 15), Zahlen vereinheitlicht (38 verdächtige Wände, Negativfall U = 0.320), Zeitachse und Ablage nachgeführt |
