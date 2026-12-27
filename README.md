# Feldstärke im Wandel – PGA Tour Performance-Analyse 2015–2022

**Wie verändert sich die Feldstärke der PGA Tour zwischen 2015 und 2022, und was bedeutet das für die Spielerentwicklung?**

Abschlussprojekt im Modul Power BI der Weiterbildung zum Data Analyst (Juli 2026) · Einzelprojekt von **Philipp Merten**

![Titelseite des Reports](docs/bilder/00_titelseite.png)

📄 [Begleitpräsentation (PDF)](docs/Feldstaerke_im_Wandel_Einleitung.pdf)

---

## Datenbasis

| Zeilen | Spieler | Turniere | Saisons |
|---|---|---|---|
| 36.864 | 499 | 333 | 2015–2022 |

Ein Datensatz pro Spieler und Turnier mit Platzierung, Cut, Preisgeld und den **Strokes-Gained-Werten** (Off the Tee, Approach, Around the Green, Putting, Total). Strokes Gained misst, wie viele Schläge ein Spieler gegenüber dem Durchschnitt des Feldes gewinnt (positiv) oder verliert (negativ).

Quelle: ASA PGA Tour Data, Turnierebene (öffentlich auf Kaggle als „PGA Tour Golf Data 2015–2022“). Die Rohdaten sind nicht im Repository enthalten.

## Der Report

Der Bericht erzählt die Analyse in drei Kapiteln, ergänzt um zwei Drillthrough-Seiten und eine Quickinfo.

### 1. Management Overview: „Die PGA Tour wird lukrativer, aber auch enger“

![Management Overview](docs/bilder/01_management_overview.png)

- KPI-Karten mit Trend und Zielwert für Preisgeld, Konsistenz-Index und Cut-Quote
- Kombidiagramm: durchschnittliches Preisgeld und Konsistenz-Index je Saison
- Karte mit Preisgeldern nach Austragungsland

### 2. Feldstärke im Verlauf: „Woran sich das Feld verdichtet“

![Feldstärke im Verlauf](docs/bilder/02_feldstaerke.png)

- Konsistenz-Index je Strokes-Gained-Kategorie über die Saisons
- Streudiagramm Preisgeld vs. SG-Wert mit **What-if-Parameter** für die Ausreißer-Schwelle (in Standardabweichungen)
- **Feldparameter** zur Auswahl der SG-Kategorie
- Quickinfo mit den vier SG-Kategorien je Turnier:

<p align="center"><img src="docs/bilder/06_tooltip.png" alt="Quickinfo" width="560"></p>

### 3. Spieler & Geografie: „Wer sich in einem engen Feld trotzdem durchsetzt“

![Spieler und Geografie](docs/bilder/03_spieler_geografie.png)

- Karte mit Drilldown vom Land bis zum Austragungsort
- Streudiagramm Top-10-Quote vs. Konsistenz-Index, gruppiert nach Anzahl Teilnahmen
- Ranking „Die Konstanten an der Spitze“ und der Wert eines geschafften Cuts

### Drillthrough-Seiten

| Spieler-Detail | Turnier-Detail |
|---|---|
| ![Drillthrough Spieler](docs/bilder/04_drillthrough_spieler.png) | ![Drillthrough Turnier](docs/bilder/05_drillthrough_turnier.png) |
| Karriereverlauf, Turnierhistorie und eine **Simulation**: Wie verändert sich der Ø SG Total, wenn sich ein Spieler in einer Kategorie verbessert? | Teilnehmerfeld mit allen SG-Werten und Verteilung der Spielstärke |

## Wichtigste Erkenntnisse

- Das durchschnittliche Preisgeld ist seit 2015 um rund **31 %** gestiegen (2022: 8,78 Mio. $ je Turnier).
- Gleichzeitig rückt das Feld näher zusammen: Der Konsistenz-Index (Streuung des SG Total je Turnier) ist 2022 auf seinen Tiefstwert gefallen.
- Am stärksten gleichen sich die Spieler im **Annäherungsspiel (Approach)** und beim **Putten** an.
- Spitzenleistung und Konstanz schließen sich nicht aus: Jon Rahm verbindet eine der höchsten Top-10-Quoten (49,6 %) mit einem der besten Konsistenzwerte. Dustin Johnson erreicht eine ähnliche Quote, schwankt aber deutlich stärker.
- Strokes-Gained-Daten liegen fast nur für Turniere in den USA und Kanada vor. Die Analyse bildet daher vor allem das nordamerikanische Feld ab.

## Datenmodell und Umsetzung

- **Power Query:** Staging-Abfragen für Spieler, Turniere und Ergebnisse, Mapping-Tabelle für US-Bundesstaaten
- **Sternschema:** Faktentabelle `Fact_Ergebnisse` mit den Dimensionen `Dim_Player`, `Dim_Tournaments` und `Dim_Datum`
- **DAX:** rund 60 Measures in zwei Measure-Tabellen (Basis und Analyse), unter anderem Cut-Quote, Top-10-Quote, Konsistenz-Index (Standardabweichung des SG Total), Spannweiten, Vorjahresvergleiche, Z-Score für Ausreißer und die SG-Simulation
- **Interaktivität:** Navigation per Lesezeichen mit aktivem Seitenzustand, Drillthrough, Quickinfo-Seite, What-if-Parameter, Feldparameter
- **Row-Level Security:** Beispielrolle „Aktuelle Trainer“, die nur Turniere ab der Saison 2020 sieht
- **Design:** eigenes Farbthema (JSON) und Logo

### Herausforderungen

- **Versteckte Nullwerte in DAX:** Leere Platzierungen (BLANK) wurden bei Vergleichen wie `<= 10` als 0 gewertet, sodass Cut-Verpasser als Top-10 zählten. Lösung: expliziter Ausschluss über eine zusätzliche Filterbedingung.
- **Saison statt Kalenderjahr:** Die PGA-Tour-Saison läuft über den Jahreswechsel, deshalb basieren die Vorjahresvergleiche auf der Saison statt auf der Standard-Zeitintelligenz.
- **Lückenhafte Messdaten:** Für internationale Turniere fehlen Strokes-Gained-Werte. Das ist im Report offen gekennzeichnet.

## Projektstruktur

Der Report liegt im **Power-BI-Projektformat (.pbip)**. Datenmodell, Measures und Report-Layout sind dadurch als Textdateien lesbar, die Daten selbst sind nicht enthalten.

```
pga-tour-feldstaerke-powerbi/
├── Philipp_Golf_Abschlussprojekt.pbip           # Projekt in Power BI Desktop öffnen
├── Philipp_Golf_Abschlussprojekt.SemanticModel/ # Datenmodell (TMDL): Tabellen, Measures, Beziehungen, Rollen
├── Philipp_Golf_Abschlussprojekt.Report/        # Report-Layout: Seiten, Visuals, Lesezeichen
├── assets/                                      # Logo, Icon und Farbthema
└── docs/                                        # Begleitpräsentation und Screenshots
```

Die DAX-Measures stehen in `Philipp_Golf_Abschlussprojekt.SemanticModel/definition/tables/Basis-Measures.tmdl` und `Analyse-Mearures.tmdl`.

## Öffnen

1. Den Datensatz herunterladen (Kaggle: „PGA Tour Golf Data 2015–2022“, Datei `ASA All PGA Raw Data - Tourn Level.csv`).
2. `Philipp_Golf_Abschlussprojekt.pbip` in Power BI Desktop öffnen.
3. Unter **Daten transformieren → Datenquelleneinstellungen** den Pfad zur CSV anpassen und aktualisieren.

## Tech-Stack

Power BI Desktop · Power Query (M) · DAX · TMDL / Power-BI-Projekt (.pbip)
