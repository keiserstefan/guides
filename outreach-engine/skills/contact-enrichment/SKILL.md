---
name: contact-enrichment
description: Findet zu einem Signal die richtige Ansprechperson mit persönlicher, validierter E-Mail-Adresse, prüft Dubletten im CRM und legt Kontakte sauber an. Keine Sammeladressen, festes Budget pro Lauf. Nach dem Signal-Radar oder auf Zuruf "anreichern", "wer ist zuständig".
---

# Kontakt-Anreicherung

Ein gutes Signal an die falsche Person ist ein verlorenes Signal. Dieser Skill findet die Person, die den Anlass operativ verantwortet, und belegt, wie sie erreichbar ist.

## ANPASSEN

- Zielrollen pro Segment, z. B. Portfolio Manager, Asset Manager, Leitung Betrieb. Die Rolle, die den Entscheid vorbereitet, schlägt oft die Rolle, die ihn unterschreibt
- Budget: höchstens `{{BUDGET}}` Kontakte pro Lauf (Vorschlag 25)
- Anreicherungsdienst und CRM
- Ob der Skill im CRM Kontakte anlegen darf (Standard: ja, verknüpft mit Firma und Signal)

## Ablauf

1. Signal lesen: Firma, Anlass, Zugang (direkt oder über Kanal).
2. Bei Zugang über Kanal: Ansprechperson beim Kanal suchen, nicht beim Endkunden.
3. CRM prüfen: Gibt es die Firma, gibt es Kontakte in der Zielrolle, wer ist Owner. Vorhandene Kontakte vor neuen.
4. Öffentliche Quellen: Website (Team, Impressum, Medienmitteilungen), Handelsregister, Geschäftsbericht, Fachartikel, Konferenzprogramme.
5. Anreicherungsdienst nur für Personen, die in Schritt 4 namentlich belegt sind. Budget mitzählen.
6. Adresse validieren: Muster der Domain belegt (mindestens eine bekannte Adresse im gleichen Muster), oder Adresse direkt publiziert.
7. Kontakt anlegen oder aktualisieren, mit Quelle und Datum im Notizfeld.

## Regeln

- Nur vollständige persönliche Adressen. Keine Sammeladressen (info@, office@, kontakt@, verwaltung@). Findet sich keine, steht im Feld "nicht publiziert" und die Zentrale als Telefon.
- Keine geratenen Adressen. Ein vermutetes Muster wird mit `[PRÜFEN]` markiert und nicht verwendet, bis es bestätigt ist.
- Zwei Personen pro Firma sind besser als eine: eine operative, eine entscheidende.
- Keine privaten Daten (Privatadresse, private Handynummer, Social-Media-Privatprofile).
- Dubletten vor dem Anlegen prüfen: gleiche Adresse, gleicher Name in gleicher Firma.

## Ausgabe

Pro Signal eine Liste: Name, Rolle, Adresse, Typ (publiziert, validiertes Muster, nicht publiziert), Quelle, CRM-Status (neu, aktualisiert, vorhanden). Am Schluss: verbrauchtes Budget.
