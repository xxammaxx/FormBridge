# Finanzplanung — FormBridge, Prototype Fund 2027

**Stand:** 13.11.2026 · **Status:** Planungshypothese, **keine** Bewilligungsberechnung · **Grundlage:** [Finanzmodell v4](../decision/financial-model.md), [Quellenregister](../decision/source-register-2026-11-13.md), [Q3](../decision/q3-clarification.md)
**Wichtig:** Q3/Q3b bleiben offen. Die konservative Planung ist **47.381,25 €**, nicht 47.500 €.

## 1. Baseline 950 h

| Position | Betrag |
|---|---:|
| Arbeitsstunden | 950 |
| Stundensatz | 50,00 € |
| Personalkosten (PK) | **47.500,00 €** |
| Gemeinkosten (5 % PK, Floor) | **2.375,00 €** |
| Gesamtkosten (G) | **49.875,00 €** |
| Förderung (95 %, Floor) | **47.381,25 €** |
| Eigenanteil (5 %) | **2.493,75 €** |
| Kommunizierte Maximalförderung | 47.500,00 € |
| **Q3-Differenz** | **118,75 €** |

**Kontoauszug-Saldo:** **2.500,00 €** empfohlen; deckt die strenge Lesart (2.493,75 €) und die FAQ-Lesart (2.500,00 €).

## 2. Alternative 850 h

| Position | Betrag |
|---|---:|
| Arbeitsstunden | 850 |
| Stundensatz | 50,00 € |
| Personalkosten | **42.500,00 €** |
| Gemeinkosten (5 %) | **2.125,00 €** |
| Gesamtkosten | **44.625,00 €** |
| Förderung (95 %) | **42.393,75 €** |
| Eigenanteil (5 %) | **2.231,25 €** |

**Wirkung:** 4.987,50 € weniger Förderung als bei 950 h; 262,50 € weniger Eigenanteil. Dafür 100 h weniger Kapazitätsdruck. Die 850-h-Variante ist die realistische Wahl, wenn die Vollzeitkapazität nicht sicher ist.

## 3. Sensitivität 800 h (nicht Antragsoption)

Die 800-h-Variante ist eine **Sensitivitätsrechnung**, keine wählbare Antragsoption. Sie zeigt den linearen Effekt einer weiteren Reduktion; Plan und Runbook sind auf 950/850 ausgelegt.

| Position | Betrag |
|---|---:|
| Arbeitsstunden | 800 |
| Personalkosten | 40.000,00 € |
| Gemeinkosten | 2.000,00 € |
| Gesamtkosten | 42.000,00 € |
| Förderung (95 %) | **39.900,00 €** |
| Eigenanteil | 2.100,00 € |

## 4. Annahmen (explizit)

| Annahme | Wert | Status |
|---|---|---|
| Stundensatz | 50,00 €/h | FAQ/Handbuch; höherer Satz nur mit Rechnungsnachweis |
| Max. Stunden | 950 h | Handbuch Frage 14 |
| Gemeinkosten | 5 % der Personalkosten | FAQ Förderung 02; optional |
| Förderquote | 95 % | RL Nr. 5 |
| Gesamtkosten-Cap | 50.000,00 € | RL Nr. 5 |
| 6-Monats-Laufzeit | 01.06.–30.11.2027 | PTF-Details |
| Keine weiteren Kostenpositionen | PK + GK | öffentlich belegte Positionen; weitere Positionen nicht behauptet |
| Keine De-minimis-Vorbelastung | 0 € | **Owner-Bestätigung 25.11.2026** (Erklärung im formalen Antrag) |
| Keine weiteren Förderungen | 0 € | **Owner muss prüfen** |
| Eigenmittel als Zeit + Liquiditätsnachweis | 2.500 € Saldo | FAQ/RL; keine Barzuzahlung behauptet |

### 4.1 Optionaler RF1-Vergleich (PX-51 Delta, 19.11.2026)

Kein zusätzlicher Stunden- oder Förderbetrag: bis 30 h in M4 der 950-h-Variante, bis 15 h in M4 der 850-h-Variante. Bestehende Beträge, Eigenanteil und Q3/Q3b unverändert. Nur tatsächlich eigene Entwicklungs-/Messarbeit. RF1-Inferenz, Adapterberechnung und Evaluation erfolgen lokal; keine GPU-Miete oder externen Inferenz-API-Kosten für RF1 veranschlagt. Externe KI als geprüftes Entwicklungshilfsmittel begründet keine zusätzliche Kostenposition; keine stillen Ausgaben. Allgemeine Gewichtsraumforschung im unabhängigen Lab separat finanzieren und zeitlich abgrenzen, keine Doppelabrechnung. Eine spätere Änderung bedürfte ausdrücklicher Freigabe und ggf. schriftlicher Kostenklärung. [RF1-Ergänzungsblatt](lora-research-extension-2026-11-19.md).

## 5. Q3/Q3b — offene Berechnungslogik

- **Q3:** FAQ nennt 47.500 € = 950 h × 50 €; RL Nr. 5 fördert 95 % von PK+GK mit G ≤ 50.000 €. Bei 950 h + 5 % GK ist F = **47.381,25 €**. Die 47.500 € sind nur bei G = 50.000 € erreichbar (z. B. 1.000 Gesamtstunden ohne GK, GK = 5 % des Gesamtbudgets oder nachgewiesener Satz ab 50,125313 €/h). Keine Variante ist offiziell bestätigt.
- **Q3b:** Second Stage 633 h = **31.570,87 €**; 634 h = **31.620,75 €**; FAQ nennt 31.667 €. 31.650 € sind Personalkosten, nicht Förderung.
- **Anfrage:** Entwurf in [Q3](../decision/q3-clarification.md) §7; **nicht versendet**. Versand nur mit Owner-Freigabe.

## 6. Cash-Flow (950 h)

| Rate | Zeitpunkt | Zeitraum | Betrag |
|---|---|---|---:|
| 1 | 01.07.2027 | Juni | 7.896,87 € |
| 2 | 01.10.2027 | Juli–September | 23.690,62 € |
| 3 | 01.01.2028 | Oktober–November | 15.793,76 € |
| **Summe** | | | **47.381,25 €** |

- Monatskosten: 8.312,50 €.
- Erstes Monatsloch: 415,63 €.
- Kumulativer Cash-Peak am 30.09.2027: **25.353,13 €** (extern 23.690,63 €; eigen 1.662,50 €).
- Quartalsausgabe Juli–September: 24.937,50 € (nicht der kumulative Peak).

## 7. Second Stage (optional)

| Variante | PK | GK | G | F | EA |
|---|---:|---:|---:|---:|---:|
| 633 h | 31.650,00 | 1.582,50 | 33.232,50 | **31.570,87** | 1.661,63 |
| 634 h | 31.700,00 | 1.585,00 | 33.285,00 | **31.620,75** | 1.664,25 |
| Cap 33.337 € | — | — | 33.337,00 | 31.670,15 | — |

Die Second Stage ist nur bei initialer Bewerbung mitbeantragbar; keine Code-Meilensteine; 50-€/h-Cap.

## 8. De-minimis

- 300.000 € pro Unternehmen in einem **rollierenden** Dreijahreszeitraum (VO (EU) 2023/2831 Art. 3 Abs. 2; RL Anlage Nr. 1).
- Die Förderung inkl. Second Stage zählt mit.
- **Vorbelastung: 0 €** — vom Owner am 25.11.2026 bestätigt (keine De-minimis-Beihilfen in den letzten drei Jahren). Die De-minimis-Erklärung wird mit dem formalen Antrag abgegeben; Werte gehören nicht in dieses öffentliche Repository.
- Bei Vorbelastung 300.000 € ist keine De-minimis-Förderung mehr möglich; bei 260.000 € wäre F auf 40.000 € begrenzt.

## 9. 10-Monats-Option

RL Nr. 4 erlaubt 6 + 4 Monate; RL Nr. 5 begrenzt die zweite Phase auf 33.337 € Gesamtkosten. Kombinierter Cap: 83.337 €; Fördercap **79.170,15 €**; FAQ nennt 79.167 €. Nur relevant, falls der Owner 10 Monate beantragt. Nicht Baseline.

## 10. Was diese Planung nicht ist

- Keine Förderzusage, keine Bewilligungsberechnung, keine Rechtsberatung.
- Keine Aussage, dass das Portal 47.381,25 € oder 47.500 € auszahlt (Q3).
- Keine Aussage über Steuern, Sozialversicherung oder betriebswirtschaftliche Kosten; diese sind nicht Teil der PTF-Kostenbasis und müssen vom Owner separat geklärt werden.
- Keine erfundenen persönlichen Angaben oder De-minimis-Historien.

## 11. Reproduzierbarkeit

Die Rechnung ist mit [validation/financial_model.py](../decision/validation/financial_model.py) und **120 Finanztests + 23 Evidenztests (143)** reproduzierbar:

```bash
python3 -m unittest discover -s docs/funding/decision/validation -p 'test_*.py' -v
```
