# Bewerbungspaket FormBridge — Index

**Stand:** 20.11.2026 (RF1-Offline-Nachweis) · **Status Bewerbungspaket:** `READY_FOR_OWNER_INPUT` · **Status Portal-Preflight:** `READY_WITH_EXPLICIT_BLOCKERS` · **Frist:** 30.11.2026, 15:00 Uhr MEZ
**Review-PASS Bewerbungspaket:** `9ed862253da0be133157540ae0891d26bf65ade9` (Basis) · **Gründungs-Delta:** `d062d9db` ([Review](../decision/review-founder-strategy-2026-11-13.md)) · **Readiness-Delta:** `ef968f9` — Reviewer A/B **PASS**, Status `READY_WITH_EXPLICIT_BLOCKERS` ([Review](review-application-readiness-2026-11-14.md))

## Statusachsen

Die Achsen sind unabhängig; es gibt keine Gesamthierarchie zwischen ihnen.

| Achse | Token | Bedeutung | Geltungsbereich |
|---|---|---|---|
| Paketstatus | `READY_FOR_OWNER_INPUT` | Bewerbungspaket vor Owner-Freigabe | application/README.md |
| Dokumentgate | `READY_FOR_PORTAL_FIELDS` | Bewerbungstext/Feldvorlage portalfertig | application-final-de.md; validation-report.md:6 |
| Portal-Preflight | `READY_WITH_EXPLICIT_BLOCKERS` | Portalvorbereitung mit ausdrücklich benannten Blockern | application/README.md; portal-preflight-2026-11-14.md |
| Förderempfehlung | `CONDITIONAL_GO` | Förderempfehlung F3 unter Bedingungen | decision-report.md:7 |
| Entscheidungs-Gate | `VALIDATED_WITH_OPEN_QUESTIONS` | Finanzkern geprüft, Q3/Q3b offen | decision/final-validation-report.md:23,127 |
| Prüfstatus | `PASS` / `PASS_WITH_BLOCKERS` / `DELTA_VALIDATED_WITH_BLOCKERS` | Review-/Revalidierungsstatus | review-report.md; validation-report.md:24; revalidation-*.md |

| Dokument | Zweck | Status |
|---|---|---|
| [application-final-de.md](application-final-de.md) | Vollständiger deutscher Bewerbungstext mit Wortlimits; **§11–§15 und §18 final**, keine Textplatzhalter mehr; offen sind nur die Portal-Stammdaten A2–A5 | READY_FOR_PORTAL_FIELDS |
| [portal-field-mapping.md](portal-field-mapping.md) | Offizielle Fragen, Wortlimits, Antwortzuordnung, Portal-Unbekannte | READY_WITH_PORTAL_CHECK |
| [six-month-development-plan.md](six-month-development-plan.md) | 950-h-Plan, 850-h-Alternative, Deliverables, Tests, Risiken | DELTA_VALIDATED |
| [budget-final.md](budget-final.md) | Baseline 950 h, 850-Variante, 800-Sensitivität, Q3/Q3b, Cash-Flow, De-minimis | DELTA_VALIDATED |
| [lora-research-extension-2026-11-19.md](lora-research-extension-2026-11-19.md) | Optionaler RF1-Vergleich (PX-51 Delta), offene Nachnutzungsartefakte, Budget-/Offline-Gate | PROPOSED / NOT_RUN |
| [local-llm-evidence-strategy-2026-11-20.md](local-llm-evidence-strategy-2026-11-20.md) | Parallele RF1-Forschung (PX-51 Delta), Offline-Nachweis, getrennte Homelab-Vorarbeit | PROPOSED / NOT_RUN |
| [revalidation-offline-rf1-2026-11-20.md](revalidation-offline-rf1-2026-11-20.md) | Dokumentarischer Abgleich der aktuellen Fassung | DELTA_VALIDATED_WITH_BLOCKERS |
| [revalidation-lora-2026-11-19.md](revalidation-lora-2026-11-19.md) | Delta-Prüfung (vorherige Reviews gelten nur für ihre Basis-SHAs) | DELTA_VALIDATED_WITH_BLOCKERS |
| [innovation-evidence.md](innovation-evidence.md) | Prior Art, Abgrenzung, belegte vs. getestete Aussagen | DELTA_VALIDATED |
| [owner-checklist.md](owner-checklist.md) | M1–M9, persönliche Angaben, Owner-Entscheidungen | OWNER_ACTION |
| [owner-input-request.md](owner-input-request.md) | Minimal zusammengefasste Owner-Abfrage | OWNER_ACTION |
| [owner-decision-gate.md](owner-decision-gate.md) | Minimale Owner-Entscheidungen und Gate-Stufen | OWNER_ACTION |
| [portal-preflight-2026-11-14.md](portal-preflight-2026-11-14.md) | Live-Portalstatus, Feldvorlage, fehlende Owner-Angaben, Q2-Risiko | READY_WITH_EXPLICIT_BLOCKERS |
| [founder-timeline.md](founder-timeline.md) | Zeitplan Nov 2026–Jun 2027, Varianten A/B/C | REVIEWED |
| [review-report.md](review-report.md) | Unabhängige Reviews A/B (Basis) | PASS/PASS |
| [review-application-readiness-2026-11-14.md](review-application-readiness-2026-11-14.md) | Readiness-Review A/B, Q2/Portal/Finanzen | PASS (bedingt) |
| [validation-report.md](validation-report.md) | Historische Revalidierung (Basis) | PASS_WITH_BLOCKERS |
| [submission-runbook.md](submission-runbook.md) | Konkrete Einreichungsschritte | READY |
| [project-description-short.md](project-description-short.md) | Fünf-Satz- und Ein-Absatz-Beschreibung | READY |
| [Gründungsstrategie](../decision/founder-strategy-2026-2027.md) | Q2, Varianten, Sozialrechtswege | CONTRADICTED / EXTERNAL_CONFIRMATION_REQUIRED |
| [Q2-Verifikation](../decision/prototype-fund-q2-verification.md) | Fragen A–H, Quellen, Status | CONTRADICTED / EXTERNAL_CONFIRMATION_REQUIRED |
| [Jobcenter/BA-Assessment](../decision/jobcenter-grants-assessment.md) | Einstiegsgeld, §16c, Gründungszuschuss, Kombination | EXTERNAL_CONFIRMATION_REQUIRED |
| [Review Gründungsstrategie](../decision/review-founder-strategy-2026-11-13.md) | Unabhängige Reviews A/B, Residual LOW | PASS (bedingt) |
| [Post-Selection-Gründungsplan](../decision/post-selection-founding-plan.md) | Finanzamt, ESG/§16c, GZ, Tragfähigkeit, Liquidität | EXTERNAL_CONFIRMATION_REQUIRED |

**Hinweis zum Delta:** Die historischen A/B-PASS-Berichte gelten für die damaligen SHAs; die neue Fassung hat eine eigene dokumentarische Revalidierung, keine neue unabhängige Förderzusage. Der RF1-Vergleich (PX-51 Delta) ist optional und ohne zusätzlichen Förderbetrag; RF1 ausschließlich lokal; frühere Cloud-Referenzoption durch die aktuelle Offline-Abgrenzung ersetzt. Externe Kostenklärung bleibt für eine eventuelle spätere, separat freigegebene Änderung offen. Die mögliche Veröffentlichung nachnutzbarer RF1-Werkzeuge ist ein zusätzlicher Gemeinwohlbeitrag, kein zweites Förderprojekt. [Revalidierung des Offline-Deltas vom 20.11.2026](revalidation-offline-rf1-2026-11-20.md).

**Gate:** `READY_WITH_EXPLICIT_BLOCKERS` für den Portal-Preflight — Text und Feldvorlage sind vorbereitet; entschieden sind Lizenz (Apache-2.0), Stunden (950), Second Stage (Ja) und die Q19-Zusagen. Offen sind nur der authentifizierte Live-Abgleich, die Portal-Stammdaten A2–A5, De-minimis/Kapazität/Liquidität (M6–M8) und der **Stichtag** aus Q2 (Registrierung vor Förderbeginn geplant). **Keine Einreichung ohne Owner-Freigabe.**

**Verbindliche Grenzen:** keine Einreichung, keine E-Mail, keine Lizenzfestlegung ohne Owner-Freigabe (Apache-2.0 am 25.11.2026 freigegeben), keine Implementierung, keine Änderung an Feldexa/RepairProbe, kein Merge. Persönliche Daten gehören nicht in dieses öffentliche Repo.
