# Bauadministration

Vollständige Bauadministration als **eine einzige HTML-Datei** – ohne Server, ohne Installation, ohne Cloud. Einfach `index.html` im Browser öffnen; alle Daten bleiben lokal im Browser-Speicher (localStorage).

## Funktionen

- **Adressen**: Firmen und Privatpersonen, Anrede (Herr/Frau/Familie), Persönlichkeit (Sie/du), Kontaktpersonen mit Rollen
- **Projekte**: Bauprojekte mit Beteiligten (Bauherr, Architekt, Unternehmer …), Parzellen, Status
- **Verträge & Auftragsbestätigungen**: automatische Nummerierung (WV-/AB-JJJJ-Nr.), Druckansicht
- **Rechnungen**: Schweizer **QR-Rechnung** mit scannbarem QR-Code (SWISS QR-IBAN), Einzahlungsscheinen, Skonto-Scheinen, Positionen mit Varianten/Optionen, Textzeilen, Rabatten, MWST
  - automatische Rechnungsnummern `R-JJJJ-001`
  - Zahlungsfrist in Tagen, Skonto-Frist, Bezahltdatum
  - Standardtexte (Kopf/Schluss) in Sie- und du-Version, pro Rechnung überschreibbar
  - Übersicht mit Filter (offen/überfällig/bezahlt) und Totalzeile
- **Abrechnungen, Protokolle, Mängellisten, Offerten/Variantenvergleiche, Dashboard**
- **Dienstprogramme**: Daten exportieren/importieren (JSON), Bilder aufräumen, Absender/QR-IBAN, Standardtexte

## Nutzung

1. `index.html` herunterladen und im Browser öffnen (Chrome/Edge/Firefox/Safari)
2. Unter ⚙ Dienstprogramme → „Absender / QR-IBAN" deine Firma und QR-IBAN erfassen
3. Fotos, Logos im Ordner `bilder/` neben der Datei ablegen und Pfad angeben (spart Browser-Speicher)

## Daten & Backup

Alle Daten liegen im localStorage des Browsers. Regelmässig über **Dienstprogramme → ↧ Daten exportieren** als JSON sichern. Die Datei kann auf jedem Gerät importiert werden.

## Technologie

Vanilla HTML/CSS/JavaScript, keine Abhängigkeiten, kein Build-Schritt. QR-Rechnung inkl. QR-Code-Generierung und Prüfziffernberechnung in reinem JavaScript.

## Lizenz / Haftung

Privates Projekt von [Poeggi1965](https://github.com/Poeggi1965). Nutzung auf eigene Verantwortung; QR-Rechnung vor produktivem Einsatz mit deiner Bank testen.
