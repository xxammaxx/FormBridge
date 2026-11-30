Eingereichter Wortlaut, Stand 2026-11-30 13:00, Portal-Texte unverändert.

## P1 Projekt in einem Satz (Limit 30)

FormBridge ist ein geplantes freies, lokal laufendes Softwaremodul, das statische Behörden-PDFs analysiert, Formularfelder nachvollziehbar versionierten FIM-Datenfeldern zuordnet und prüfbare, strukturierte Ergebnisse bereitstellt.

## P2 Projektbeschreibung - Variante A (Limit 100)

Im Förderzeitraum entsteht eine eigenständige Open-Source-Bibliothek mit CLI. Sie erkennt Formularfelder in nicht interaktiven, born-digitalen Behörden-PDFs und ordnet sie nachvollziehbar versionierten FIM-Datenfeldern zu. Unsicherheit bleibt UNKNOWN; Menschen prüfen kritische Vorschläge. Parallel zur regelbasierten Modulentwicklung untersuche ich optional, ob PX-51 Delta, inkrementelle Kontextverdichtung und kontrollierte Inferenz kleine lokale Sprachmodelle ohne Gewichtsänderungen effizient spezialisieren. Die Inferenz bleibt offline; ein unabhängiger Verifier prüft die Provenienz. Entstehende eigene Analyse-, Protokoll- und Testwerkzeuge werden nach Rechteklärung offen veröffentlicht, auch bei negativen Ergebnissen. Referenz ist Wohngeld S00000159. Scans, Produkt-UI und Behördenanschluss bleiben ausgeschlossen; der Kern ist ohne KI nutzbar.

## P3 Gesellschaftliche Herausforderung (Limit 175)

Ein Teil der amtlichen Formulare wird als statische PDF bereitgestellt und ist nicht interaktiv ausfüllbar. Bei der digitalen Bearbeitung können manuelle Felderfassung, doppelte Eingaben oder externe Dienste erforderlich werden. Der eGovernment MONITOR 2026 zeigt: 50 % erledigten ihr letztes Anliegen vollständig offline, 24 % nutzten einen Medienbruch; 68 % davon unfreiwillig. Die Studie misst Medienbrüche allgemein, nicht PDFs als Ursache. Im geprüften Referenzfall, dem Fürther Wohngeldantrag, liegt genau ein solches statisches PDF vor. Gleichzeitig fehlt in den geprüften offenen Projekten eine offene, prüfbare Brücke zwischen dem sichtbaren PDF und den versionierten FIM-Datenfeldern, die Verwaltungsverfahren bereits beschreiben.

Besonders relevant ist diese Lücke für Anträge mit sensiblen Daten, etwa Sozialleistungen, sowie für Beratungsstellen und Kommunen. FormBridge setzt nicht beim Endnutzer, sondern bei der Software an, die solche Anträge baut: Wenn Zuordnungen nachvollziehbar und unsicherheitsbewusst sind, können darauf aufbauende Anwendungen Medienbrüche reduzieren, ohne vertrauliche Daten an einen zentralen Dienst zu geben. Das ist kein Ersatz für Rechtsberatung oder Behördenentscheidungen, sondern eine technische Grundlage für verlässlichere digitale Verfahren. Nachnutzbare Werkzeuge können weitere Digitalisierungsprojekte unterstützen.

## P4 Technische Umsetzung (Limit 175)

FormBridge entsteht als Python-Bibliothek mit CLI und API. PDF-Textlage und Layout werden extrahiert; ein versionierter Regelkatalog ordnet Label und Abschnittskontext gültigen FIM-Zielpfaden zu. Kandidaten werden gegen Schema und Codelisten geprüft, mit Koordinaten und Confidence. Unsicherheit bleibt UNKNOWN; kritische Zuordnungen erfordern menschliche Freigabe. Der obligatorische Regelkern funktioniert offline ohne KI. Parallel zur weiteren Entwicklung untersuche ich optional kleine lokale Modelle mit PX-51 Delta, Kontextverdichtung und kontrollierter Inferenz ohne Gewichtsänderungen. Verglichen werden Regeln, unverändertes Modell und protokollgesteuertes Modell bei einer Mehrdeutigkeitsklasse. Bei fehlendem Mehrwert auf ungesehenen Fällen bleibt KI deaktiviert. Inferenz und Protokollversuche bleiben lokal. Ein Controller koordiniert Modell und deterministische Skripte. Externe KI liefert höchstens maschinenlesbare Hypothesen zu synthetischen Tests; reale Dokumente, OCR-Texte und daraus abgeleitete Daten bleiben lokal. Ich verantworte und prüfe die Entwicklung. Netzgesperrte Abnahme, Modell-/Protokollhashes und reproduzierbare Messberichte belegen den Betriebsweg. Das FB-1-Manifest und ein unabhängiger Verifier dokumentieren PDF-, Schema-, Review- und gegebenenfalls Protokollprovenienz. Ausgabevalidierung erfolgt gegen dokumentiert normalisiertes XSD bzw. FITKO-JSON-Schema. Eigene entstandene Forschungswerkzeuge und Ergebnisse werden nach Rechteklärung offen veröffentlicht. Keine Feldexa-Abhängigkeit, keine Behördenübermittlung.

## P5 Aktueller Stand / Neuerungen (Limit 100)

Die Idee ist erforscht, das Modul ist nicht implementiert. Vorarbeit: Prior-Art-Audit über 13 Projekte, Fürther Wohngeldantrag/FIM S00000159 v1.4, 30-Feld-Referenzdatensatz, Spezifikation und 170 XSD-Parser-Meldungen (1 NCName + 169 D2). Separate Homelab-Erfahrungen mit lokaler Dokumentenverarbeitung und Qwen illustrieren vorhandene praktische Infrastruktur; sie sind kein FormBridge-Nutzennachweis. PX-51 Delta wird nach eigener Erfahrung bereits in Entwicklungsagenten eingesetzt; kontrollierte RF1-Messungen stehen aus. Separate Gewichtsraumversuche dienen als Vergleichsbasis. Vorarbeiten werden nicht abgerechnet. Im Förderzeitraum entstehen eigenständiger Regelkern, Review, Verifier, Testkorpus und optional der lokale Protokollvergleich mit nachnutzbaren Forschungswerkzeugen. Feldexa bleibt unabhängiges, nicht gefördertes Produkt.

## P6 Link zum bestehenden Projekt

https://github.com/xxammaxx/FormBridge

## P7 Innovation (Limit 100)

FormBridge kombiniert statisches Behörden-PDF, versionierte FIM-IDs, UNKNOWN, menschliche Freigabe, überprüfbare Provenienz und unabhängigen Verifier. Formularagent migriert Definitionen ohne PDF-Eingang, KIWO extrahiert cloudbasiert ohne FIM-Koordinaten, CommonForms erkennt Felder ohne FIM-Semantik; FITKO liefert Schema-Infrastruktur. Im begrenzten 13-Projekte-Audit fehlte die Gesamtkette; geeignete Bausteine werden nach Rechteprüfung nachgenutzt. Parallel untersucht RF1, ob PX-51 Delta und kontrollierte Inferenz auf älterer Hardware Zuordnungsqualität und Ressourcenbedarf verbessern. Offene, reproduzierbare Protokoll- und Prüfwerkzeuge könnten anderen Digitalisierungsprojekten ressourcenschonende KI-Anpassungen ermöglichen. Auch negative Befunde werden dokumentiert. Keine behauptete Erstmaligkeit, kein bereits belegter Modell- oder Ressourcenvorteil.

## P8 Zielgruppe und Zugang (Limit 100)

Primär: Entwicklerinnen und Maintainer freier Verwaltungssoftware, Entwicklerinnen in Kommunen und IT-Dienstleistern sowie die FIM-/OZG-Community. Sie erhalten eine Bibliothek und CLI, die sie in eigene Produkte integrieren können. Erreicht werden sie über das öffentliche GitHub-Repository, technische Dokumentation, Vorträge und Austausch im FIM-/FITKO-Umfeld sowie über bestehende Open-Source-Netzwerke. Open Source, damit andere Infrastruktur und gegebenenfalls entstehende Protokollwerkzeuge prüfen, erweitern und unabhängig betreiben können. Sekundär profitieren Bürgerinnen und Verwaltungsmitarbeitende über Anwendungen, die FormBridge einsetzen. Eine direkte Endnutzer-UI ist nicht Teil des Vorhabens; Feldexa 2.0 ist die vorgesehene erste Anwendung, aber nicht integriert und nicht Teil des Förderumfangs.

## P9 Meilensteine (Limit 100)

1. Monat: CLI-Grundgerüst, PDF-Textlage, Schema-Hash, FB-1, Normalisierung und CI.
2. Monat: Regelkatalog, Feldkandidaten, Confidence/UNKNOWN, erste End-to-End-Tests.
3. Monat: Goldstandard, Review-CLI, Codelisten, Baseline; externe Testpersonen gewinnen.
4. Monat: Abschnitts-Disambiguierung, Hard Gates, Held-out-PDF; parallel optionaler lokaler PX-51-Delta-Vergleich samt Offline-Nachweis bei gesichertem Kernfortschritt.
5. Monat: Emit/Validate/Verify, 10 Negativtests, mindestens 3 FIM-XSDs (5 Stretch).
6. Monat: Review-Zeit, Dokumentation, FOSS-Release, Abschlussbericht einschließlich nachnutzbarer RF1-Artefakte und negativer Ergebnisse, sofern der Versuch stattfindet.
Jeder Meilenstein endet mit reproduzierbarem Testlauf und öffentlichem Bericht.

## T1 Team Ja/Nein (Limit 30)

Nein, ich bewerbe mich als Einzelperson.

## E1 Bisherige Softwareprojekte (Limit 100)

Als Alleinentwickler konzipiere, implementiere und teste ich:
1. Feldexa 2.0 (https://github.com/xxammaxx/Feldexa_2.0): Android-App für digitale Formulare mit PDF-Import, lokaler Verarbeitung und verschlüsselter Ablage (Überführung meiner privaten Vorarbeit Umliva in modulare Open-Source-Bausteine).
2. FormBridge (https://github.com/xxammaxx/FormBridge): Öffentliche Vorarbeiten zur Zuordnung statischer Wohngeld-PDFs zu FIM-Datenfeldern inkl. XSD-Defektanalyse, Referenzdatensatz und Prior-Art-Audit. Parallel bereite ich dort einen lokalen Vergleichsversuch vor, der prüft, ob ein kleines Offline-Sprachmodell mit PX-51 Delta und kontrollierter Inferenz mehrdeutige Formularfelder besser zuordnen kann als regelbasierte Zuordnung oder das unveränderte Modell.

## E2 Q4 Förderfähigkeit (Ja/Nein)

Nein.

## E4 Arbeitsstunden

950

## E4 Begründung Arbeitsstunden

950 h entsprechen der maximalen Stundenzahl für Einzelpersonen; die Aufteilung ist im Sechs-Monats-Plan dokumentiert. Eine realistische 850-h-Variante liegt in budget-final.md.

## E5 Motivation / Erfahrung (Limit 100)

Ich bin technischer Autodidakt mit praktischer Erfahrung in CNC-Zerspanung, Elektronik, Reparatur und Automatisierung. Aus dieser Praxis bringe ich den Anspruch an klare Toleranzen und reproduzierbare Prüfungen in meine Softwareprojekte ein: Ich formuliere Anforderungen, entwickle Datenmodelle, Skripte und automatisierte Tests und prüfe Ergebnisse systematisch anhand konkreter Anwendungsfälle. Diese experimentelle Arbeitsweise bringe ich auch in die parallele Offline-Forschung zu PX-51 Delta ein. Aus eigener Erfahrung kenne ich die Hürden beim Ausfüllen von Behördenformularen. Mit FormBridge möchte ich die Verarbeitung solcher Formulare nachvollziehbar machen und sensible Daten lokal halten.

## S1 Second Stage Ja/Nein

Ja. (Owner-Entscheidung 25.11.2026)

## S1 Begründung Second Stage

FormBridge ist Infrastruktur; der Prototyp allein erzeugt noch keine Nutzung. Die Second Stage ist für Integration, Dokumentation und Pflege sinnvoll.

## S2 Second Stage Schwerpunkt (Limit 175)

Nach dem Prototyp braucht FormBridge vor allem Adoption und Pflege, nicht mehr Funktionsumfang. In vier Monaten will ich: (1) eine externe Integration begleiten und optional eine kommunale Testumgebung prüfen; Feldexa 2.0 bleibt optionaler Consumer, nicht geförderte Integration; (2) Integrationsrezepte, stabile Schnittstellen und Beispieldaten veröffentlichen; (3) eine kleine Regelkatalog- und Schema-Community aufbauen, mit dokumentiertem Review- und Release-Prozess; (4) Nutzertests zur Verständlichkeit von UNKNOWN und zur Review-Zeit durchführen; (5) einen Wartungsplan und eine Governance-Skizze für die Zeit nach der Förderung erstellen. Erfolg wäre: mindestens eine externe Integration, eine veröffentlichte Version 0.2 und ein dokumentierter Pflegeweg. Keine neuen Kernfunktionen, keine Produkt-UI.

## S3 Second Stage Meilensteine (Limit 100)

1. Monat: Integrationsgespräche, Anforderungsaufnahme, stabile Schnittstellenversion.
2. Monat: Erste externe Integration, Integrationsrezepte und Beispieldaten.
3. Monat: Nutzertests zu UNKNOWN/Review-Zeit, Community-Austausch, Dokumentation.
4. Monat: Version 0.2, Wartungs- und Governance-Skizze, Abschlussbericht.

## Q19a Bestätigung

Ich bin über 18 Jahre alt und habe meinen Hauptwohnsitz in Deutschland.

## Q19b Bestätigung

Ich bin damit einverstanden, die Projektergebnisse unter einer Open-Source-Lizenz (z. B. MIT-Lizenz), öffentlich zugänglich (z. B. über Github/Gitlab/Codeberg) zur Verfügung zu stellen.
