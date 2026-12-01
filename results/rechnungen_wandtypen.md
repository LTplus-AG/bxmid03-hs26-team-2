# Rechnungen U-Wert für alle Wandtypen

Modell `models/BIMcollab_Example_ARC.ifc` (Original von unserem Dozenten), Aufbau `checks/aufbau.csv`, Stand 01.12.2026.
Diese Datei wurde aus `aufbau.csv` erzeugt. Abgleich mit dem Notebook nach dem nächsten Lauf (KW 50). → Stimmt mit dem Notebook-Lauf vom 01.12.2026 überein.

**Rechenweg** nach DIN EN ISO 6946:2018-03:

```
R   = d / λ                          Gleichung (3)
R_T = Rsi + R1 + R2 + … + Rn + Rse    Gleichung (4)
U   = 1 / R_T                        Gleichung (1)
```

- Rsi = 0.13, Rse = 0.04 m²K/W (Tabelle 7, horizontaler Wärmestrom)
- ruhende Luftschicht ab 25 mm: R = 0.18 m²K/W (6.9.2, Tabelle 8)
- stark belüftete Luftschicht: diese und alle Schichten weiter aussen weglassen, Rse = Rsi = 0.13 (6.9.4)
- U als Endergebnis auf zwei signifikante Stellen runden (6.5.2)
- Grenzwert: U ≤ 0.28 W/(m²K), GModG Anlage 1 Nr. 1.1 (Referenzgebäude Wohngebäude)
- Separat modellierte Bekleidungen («Facade plating») werden nicht gerechnet. Wand und Fassade werden nur zusammen gerechnet, wenn sie im Modell ein gemeinsamer Wandtyp sind.

Schichten jeweils **von innen nach aussen**. λ-Quellen in der Spalte «Quelle».

## Übersicht

| Wandtyp | Anzahl | Dicke Modell | R_T [m²K/W] | U [W/(m²K)] | U gerundet | Ergebnis |
|---|---|---|---|---|---|---|
| Cavity wall masonry-limestone | 26 | 0.340 m | 3.342 | 0.299 | 0.30 | durchgefallen |
| Limestone 100 | 22 | 0.100 m | 0.261 | 3.833 | 3.8 | durchgefallen |
| Timberframe internal wall - limestone | 8 | 0.365 m | 5.907 | 0.169 | 0.17 | bestanden |
| Facade plating | 5 | 0.050 m | | | | nicht gerechnet |
| Exterior wall, masonry + insulation 240mm | 2 | 0.240 m | 3.251 | 0.308 | 0.31 | durchgefallen |
| pl-iso-hsb 10-38-140-12 200 | 4 | 0.200 m | 1.527 | 0.655 | 0.66 | durchgefallen |
| Stone - brick | 2 | 0.100 m | 0.293 | 3.408 | 3.4 | durchgefallen |
| Reinforced concrete (LB) | 1 | 0.370 m | 0.331 | 3.022 | 3.0 | durchgefallen |

Summe: 8 Aussenwände bestanden (Timberframe), 57 durchgefallen, 5 nicht gerechnet (Facade plating). IDS-Prüfung der Modellkopie: erwartet 8 von 70 bestanden (Facade plating ohne U-Wert fällt im IDS durch).

## Cavity wall masonry-limestone

26 Aussenwände im Modell, Wanddicke im Modell 0.340 m, Summe Schichten 0.340 m ✓

| Schicht | d [m] | λ [W/(m·K)] | Rechnung | R [m²K/W] | Quelle |
|---|---|---|---|---|---|
| Rsi | | | | 0.130 | DIN EN ISO 6946, Tab. 7 |
| Kalkstein (Naturstein), weich, Rohdichte 1800 kg/m³ | 0.100 | 1.1 | 0.100 / 1.1 | 0.091 | DIN EN ISO 10456:2010-05 Tab. 3, Gestein, Kalkstein weich (1800 kg/m³ → 1.1) |
| EPS-Hartschaum, λD 0.035 (Annahme) | 0.100 | 0.036 | 0.100 / 0.036 | 2.778 | DIN 4108-4:2020-11 Tab. 2 Z. 5.2 (λD 0.035 → λB 0.036) |
| ruhende Luftschicht 40 mm (zweischaliges Mauerwerk, offene Stossfugen gelten nicht als Lüftung: 6.9.2 Anmerkung) | 0.040 | | Tabellenwert | 0.180 | DIN EN ISO 6946:2018-03 Abschn. 6.9.2 und Tab. 8 (horizontal, ab 25 mm → 0.18) |
| Vormauerziegel/Klinker, Rohdichte 1800 kg/m³ | 0.100 | 0.81 | 0.100 / 0.81 | 0.123 | DIN 4108-4:2020-11 Tab. 1 Z. 4.1.1 (1800 kg/m³ → 0.81) |
| Rse | | | | 0.040 | DIN EN ISO 6946, Tab. 7 |
| **R_T** | **0.340** | | | **3.342** | |

U = 1 / 3.342 = **0.299 W/(m²K)**, gerundet **0.30** → > 0.28 → **durchgefallen**

## Limestone 100

22 Aussenwände im Modell, Wanddicke im Modell 0.100 m, Summe Schichten 0.100 m ✓

| Schicht | d [m] | λ [W/(m·K)] | Rechnung | R [m²K/W] | Quelle |
|---|---|---|---|---|---|
| Rsi | | | | 0.130 | DIN EN ISO 6946, Tab. 7 |
| Kalkstein (Naturstein), weich, Rohdichte 1800 kg/m³ | 0.100 | 1.1 | 0.100 / 1.1 | 0.091 | DIN EN ISO 10456:2010-05 Tab. 3, Gestein, Kalkstein weich (1800 kg/m³ → 1.1) |
| Rse | | | | 0.040 | DIN EN ISO 6946, Tab. 7 |
| **R_T** | **0.100** | | | **0.261** | |

U = 1 / 0.261 = **3.833 W/(m²K)**, gerundet **3.8** → > 0.28 → **durchgefallen**

## Timberframe internal wall - limestone

8 Aussenwände im Modell, Wanddicke im Modell 0.365 m, Summe Schichten 0.365 m ✓

| Schicht | d [m] | λ [W/(m·K)] | Rechnung | R [m²K/W] | Quelle |
|---|---|---|---|---|---|
| Rsi | | | | 0.130 | DIN EN ISO 6946, Tab. 7 |
| Kalkstein (Naturstein), weich, Rohdichte 1800 kg/m³ | 0.100 | 1.1 | 0.100 / 1.1 | 0.091 | DIN EN ISO 10456:2010-05 Tab. 3, Gestein, Kalkstein weich (1800 kg/m³ → 1.1) |
| EPS-Hartschaum, λD 0.035 (Annahme) | 0.060 | 0.036 | 0.060 / 0.036 | 1.667 | DIN 4108-4:2020-11 Tab. 2 Z. 5.2 (λD 0.035 → λB 0.036) |
| Folie, Dicke vernachlässigbar | 0.000 | | Tabellenwert | 0.000 | vernachlässigt (R ca. 0) |
| Mineralwolle, λD 0.035 (Annahme) | 0.140 | 0.036 | 0.140 / 0.036 | 3.889 | DIN 4108-4:2020-11 Tab. 2 Z. 5.1 (λD 0.035 → λB 0.036) |
| Hinterlüftung 40 mm | 0.040 | | | nicht gerechnet | DIN EN ISO 6946:2018-03 Abschn. 6.9.4 (stark belüftet: Schichten ab hier weglassen, Rse = Rsi) |
| Holzschalung (wird nicht gerechnet) | 0.025 | | | nicht gerechnet | liegt vor der Hinterlüftung |
| Rse (= Rsi, hinterlüftet) | | | | 0.130 | DIN EN ISO 6946, 6.9.4 |
| **R_T** | **0.365** | | | **5.907** | |

U = 1 / 5.907 = **0.169 W/(m²K)**, gerundet **0.17** → ≤ 0.28 → **bestanden**

## Facade plating

5 Aussenwände im Modell (alle im Geschoss «03 Roof»), Wanddicke im Modell 0.050 m.

**Nicht gerechnet.** «Facade plating» ist ein separat modelliertes Fassadenelement (20 mm EPS, 10 mm Hinterlüftung, 20 mm Marmor) und keine eigene Wand. Nach unserer Regel werden Wand und Fassade nur zusammen gerechnet, wenn sie im Modell ein gemeinsamer Wandtyp sind. Das ist hier nicht der Fall, deshalb wird kein U-Wert ins Modell geschrieben.

## Exterior wall, masonry + insulation 240mm

2 Aussenwände im Modell, Wanddicke im Modell 0.240 m, Summe Schichten 0.240 m ✓

| Schicht | d [m] | λ [W/(m·K)] | Rechnung | R [m²K/W] | Quelle |
|---|---|---|---|---|---|
| Rsi | | | | 0.130 | DIN EN ISO 6946, Tab. 7 |
| EPS-Hartschaum, λD 0.035 (Annahme) | 0.100 | 0.036 | 0.100 / 0.036 | 2.778 | DIN 4108-4:2020-11 Tab. 2 Z. 5.2 (λD 0.035 → λB 0.036) |
| ruhende Luftschicht 40 mm (Annahme: nicht belüftet) | 0.040 | | Tabellenwert | 0.180 | DIN EN ISO 6946:2018-03 Abschn. 6.9.2 und Tab. 8 (horizontal, ab 25 mm → 0.18) |
| Vormauerziegel/Klinker, Rohdichte 1800 kg/m³ | 0.100 | 0.81 | 0.100 / 0.81 | 0.123 | DIN 4108-4:2020-11 Tab. 1 Z. 4.1.1 (1800 kg/m³ → 0.81) |
| Rse | | | | 0.040 | DIN EN ISO 6946, Tab. 7 |
| **R_T** | **0.240** | | | **3.251** | |

U = 1 / 3.251 = **0.308 W/(m²K)**, gerundet **0.31** → > 0.28 → **durchgefallen**

## pl-iso-hsb 10-38-140-12 200

4 Aussenwände im Modell, Wanddicke im Modell 0.200 m, Summe Schichten 0.200 m ✓

| Schicht | d [m] | λ [W/(m·K)] | Rechnung | R [m²K/W] | Quelle |
|---|---|---|---|---|---|
| Rsi | | | | 0.130 | DIN EN ISO 6946, Tab. 7 |
| Gipsputz, Rohdichte 1000 kg/m³ | 0.010 | 0.34 | 0.010 / 0.34 | 0.029 | DIN 4108-4:2020-11 Tab. 1 Z. 1.1.2 (1000 kg/m³ → 0.34) |
| EPS-Hartschaum, λD 0.035 (Annahme) | 0.038 | 0.036 | 0.038 / 0.036 | 1.056 | DIN 4108-4:2020-11 Tab. 2 Z. 5.2 (λD 0.035 → λB 0.036) |
| Ständerfeld 140 mm laut Modell ohne Dämmung, ruhend | 0.140 | | Tabellenwert | 0.180 | DIN EN ISO 6946:2018-03 Abschn. 6.9.2 und Tab. 8 (horizontal, ab 25 mm → 0.18) |
| Sperrholz | 0.012 | 0.13 | 0.012 / 0.13 | 0.092 | DIN EN ISO 10456:2010-05 Tab. 3, Sperrholz 500 kg/m³ → 0.13 |
| Rse | | | | 0.040 | DIN EN ISO 6946, Tab. 7 |
| **R_T** | **0.200** | | | **1.527** | |

U = 1 / 1.527 = **0.655 W/(m²K)**, gerundet **0.66** → > 0.28 → **durchgefallen**

## Stone - brick

2 Aussenwände im Modell, Wanddicke im Modell 0.100 m, Summe Schichten 0.100 m ✓

| Schicht | d [m] | λ [W/(m·K)] | Rechnung | R [m²K/W] | Quelle |
|---|---|---|---|---|---|
| Rsi | | | | 0.130 | DIN EN ISO 6946, Tab. 7 |
| Vollziegel, Rohdichte 1800 kg/m³ | 0.100 | 0.81 | 0.100 / 0.81 | 0.123 | DIN 4108-4:2020-11 Tab. 1 Z. 4.1.2 (1800 kg/m³ → 0.81) |
| Rse | | | | 0.040 | DIN EN ISO 6946, Tab. 7 |
| **R_T** | **0.100** | | | **0.293** | |

U = 1 / 0.293 = **3.408 W/(m²K)**, gerundet **3.4** → > 0.28 → **durchgefallen**

## Reinforced concrete (LB)

1 Aussenwand im Modell, Wanddicke im Modell 0.370 m, Summe Schichten 0.370 m ✓

| Schicht | d [m] | λ [W/(m·K)] | Rechnung | R [m²K/W] | Quelle |
|---|---|---|---|---|---|
| Rsi | | | | 0.130 | DIN EN ISO 6946, Tab. 7 |
| Stahlbeton | 0.370 | 2.3 | 0.370 / 2.3 | 0.161 | DIN EN ISO 10456:2010-05 Tab. 3, Beton armiert 1 % Stahl, 2300 kg/m³ → 2.3 |
| Rse | | | | 0.040 | DIN EN ISO 6946, Tab. 7 |
| **R_T** | **0.370** | | | **0.331** | |

U = 1 / 0.331 = **3.022 W/(m²K)**, gerundet **3.0** → > 0.28 → **durchgefallen**

## Negativfall: Timberframe mit dünnerer Dämmung

Gleiche Regel, nur die Mineralwolle ist 0.040 m statt 0.140 m dick.

| Schicht | d [m] | λ [W/(m·K)] | Rechnung | R [m²K/W] |
|---|---|---|---|---|
| Rsi | | | | 0.130 |
| Kalkstein weich | 0.100 | 1.1 | 0.100 / 1.1 | 0.091 |
| EPS | 0.060 | 0.036 | 0.060 / 0.036 | 1.667 |
| Folie | 0.000 | | | 0.000 |
| Mineralwolle | **0.040** | 0.036 | 0.040 / 0.036 | 1.111 |
| Hinterlüftung + Holzschalung | | | | nicht gerechnet |
| Rse (= Rsi) | | | | 0.130 |
| **R_T** | | | | **3.129** |

U = 1 / 3.129 = **0.320 W/(m²K)**, gerundet **0.32** → > 0.28 → **durchgefallen**. IDS-Prüfung der Negativ-Kopie: 0 von 70 bestanden.

## Hinweise

- Die Schichtdicken sind angenommen (Summe = Wanddicke im Modell), die Dämmstoffe als EPS bzw. Mineralwolle mit λD 0.035. Siehe `requirements/anforderung.md`, Normen und Quellen.
- Homogene Schichten (Absprache mit Dozent): Holzständer sind nicht gerechnet. Bei Timberframe ist U dadurch etwas zu günstig; bei pl-iso-hsb, wo das Ständerfeld als Luftschicht gerechnet ist, eher zu ungünstig.
- Der Vergleich mit dem Grenzwert nutzt den ungerundeten U-Wert.
- Hinterlüftungen gelten als stark belüftet: Die Öffnungsfläche steht nicht im Modell, die Annahme ergibt den höheren U-Wert.
- Die Schichtreihenfolge entspricht der `IfcMaterialList` im IFC.
