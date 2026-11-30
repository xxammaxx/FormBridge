# Review — Gründungsstrategie und Q2 (docs-only Delta)

> **Testzahl-Hinweis (N1, 30.11.2026):** Die 109/19-Angaben in diesem Dokument sind historisch (Stand 13./14./19.11.2026). Aktuell: 120 Finanztests + 23 Evidenztests (143).

**Stand:** 13.11.2026 · **Geprüfter Candidate:** `d062d9dbf4a05b0e4bac38506a3a0b4deedc191c` · **Branch:** `docs/funding-decision-2026-11-13`
**Charakter:** Zwei unabhängige, read-only Reviews mit eigenen Quellenabrufen. Keine Selbstrezension. Keine Förderzusage, keine Rechtsberatung.

## Ergebnis

| Reviewer | Prüfgebiet | Verdikt | Review |
|---|---|---|---|
| **A** | Prototype-Fund-Regeln, Q2, Zeitpunkte, formaler Antrag | **STRATEGY_CONDITIONALLY_VALID** | **PASS** |
| **B** | Grundsicherungsgeld/§16b/§16c SGB II, §§93–94 SGB III, Anrechnung, Liquidität | **EXTERNAL_CONFIRMATION_REQUIRED** | **PASS** |

**Gesamtstatus:** **EXTERNAL_CONFIRMATION_REQUIRED** — die Strategie ist bedingt tragfähig, aber ohne PTF-Antwort zu Q2 und ohne bestätigten Leistungsstatus nicht abschließend validierbar.

## Geprüfter Umfang

- `docs/funding/decision/q2-employment-status.md`
- `docs/funding/decision/prototype-fund-q2-verification.md`
- `docs/funding/decision/founder-strategy-2026-2027.md`
- `docs/funding/decision/jobcenter-grants-assessment.md`
- `docs/funding/decision/external-inquiry-drafts.md`
- `docs/funding/application/founder-timeline.md`
- `docs/funding/application/owner-decision-gate.md`
- `docs/funding/application/application-final-de.md` (§11/§14)
- `docs/funding/application/validation-report.md`

## Zentrale bestätigte Aussagen

- Die **Voraussetzung „selbstständig/Freiberufler*in"** bleibt nach der JG03-FAQ Bewerbung 02 bestehen. Das Handbuch-Wort „als Privatperson" bezeichnet die **Rechtsform**, nicht den Selbstständigkeitsstatus.
- **Widersprüchlich ist der Nachweiszeitpunkt:** JG02-Wiki (03.03.2026) verlangt Steuernummer/Anmeldung zum formalen Antrag; die JG03-Checkliste nennt für Einzelpersonen keine Solo-Steuernummer.
- Der formale Antrag ist **bis Ende Februar 2027** oder **nach Rückmeldung/Workshop im März** einzureichen; der genaue Termin muss PTF-bestätigt werden.
- **Einstiegsgeld/GZ** sind vor Aufnahme der hauptberuflichen Tätigkeit zu beantragen; die Finanzamt-Registrierung ist nicht automatisch die „Aufnahme".
- **Keine pauschale Kumulierbarkeit** von PTF und Einstiegsgeld/Gründungszuschuss; keine Doppelförderungsaussage.
- Die PTF-Zuwendung ist **kein frei verfügbares persönliches Nettoeinkommen**.
- **ESG und GZ** sind systembedingt nicht gleichzeitig (Grundsicherungsgeld vs. ALG I).

## Residual LOW (nicht einreichungsblockierend)

| # | Ort | Befund |
|---|---|---|
| L1 | `founder-timeline.md` Variante A | Formulierung „Förderentscheidung abwarten" könnte die Vorleistung der Registrierung vor Bewilligung klarer benennen. |
| L2 | `prototype-fund-q2-verification.md` Frage E | „Auswahl liegt vor dem formalen Antrag" unterscheidet nicht zwischen Entscheidung und März-Rückmeldung; G/Timeline flaggen dies. |
| L3 | `q2-employment-status.md` | „spätestens Ende Februar" ist strenger als die Timeline („Ende Feb oder nach März-Rückmeldung"); konservativ, kein Blocker. |
| L4 | `financial-model.md` / `budget-final.md` | Zwei Nebenstellen ohne „Projekt-" vor „Cash-Peak"; keine Zahl betroffen. |

## Verifikation

- **Tests:** 109/109 PASS
- **Relative Links:** 0 gebrochen
- **Persönliche Daten:** keine im Repository
- **Anfragen:** unversendet
- **Portal:** `PORTAL_UNVERIFIED` (kein Login, keine Einreichung)
- **Grenzen eingehalten:** keine Anmeldung, keine steuerliche Registrierung, keine Jobcenter-/BA-Anträge, keine E-Mail, keine Lizenzfestlegung, kein Merge

## Bestätigungsumfang

Beide Reviewer haben bestätigt, dass diese Bestätigung in einem **docs-only Follow-up-Commit** protokolliert werden darf. Der Follow-up enthält **nur Hash-/Review-Metadaten**; die inhaltlich geprüfte Fassung ist `d062d9db`.

**Keine Einreichung, keine externe Kommunikation, keine rechtsverbindliche Erklärung.**
