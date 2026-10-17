# Probleme verstehen und beheben

[Alle Hilfethemen](Home)

Fehlermeldungen erklären den nächsten sinnvollen Schritt. Wiederhole einen Schreibvorgang nicht unüberlegt.

[![Der Empfang zeigt fehlende Schlüssel und Prüfhinweise direkt am Antrag.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/receive.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/receive.png)

Der Empfang zeigt fehlende Schlüssel und Prüfhinweise direkt am Antrag.

## Schritt für Schritt

1. „Key missing“: Lade am ausgewählten Zustellpunkt einen passenden privaten Entschlüsselungsschlüssel. Ein öffentlicher JWK allein reicht nicht.
2. Schlüssel abgewiesen: Vergleiche Zustellpunkt, Verwendungszweck und aktuelle Schlüsselregistrierung. Alte Nachrichten können einen früheren privaten Schlüssel benötigen.
3. Schema nicht verfügbar: Prüfe die Schema-URI in den Metadaten. Erlaube bei Bedarf öffentliche Quellen oder lade ein lokales Schema mit passender absoluter $id.
4. Zugriff verweigert: Prüfe Client-Rolle, API-Version und Zugehörigkeit des Zustellpunkts. Ein fremder Zustellpunkt wird durch seine ID nicht zu deinem eigenen.
5. Lokaler Speicher voll oder nicht verfügbar: Gib Speicherplatz frei beziehungsweise lösche nicht benötigte Vorgangskopien. Bei aktivierter Aufbewahrung wird ohne erfolgreiche Sicherung keine neue Empfangsbestätigung gesendet.
6. Bei einem unerwarteten Fehler öffne „Diagnose“, prüfe den lokalen Anwendungskern und sieh den Diagnosebericht vor dem Speichern an.

## Gut zu wissen

- Diagnoseberichte enthalten nur freigegebene technische Angaben. Fachdaten, Secrets, Schlüssel, Dateinamen und Nachrichtenkennungen werden nicht aufgenommen.
- Teile keine Secrets oder privaten Schlüssel in öffentlichen GitHub-Issues oder Screenshots. Für Fehlermeldungen reichen zunächst Version, API, Aktion und freigegebener Fehlercode.
- Ausführliche Informationen zu FIT-Connect, Schnittstellen und Schemakonventionen findest du in der offiziellen Dokumentation des Dienstes.

[Weiter: Tastatur und Lesbarkeit](Tastatur-und-Lesbarkeit)

Stand 0.1.0-dev.9. Inhalt und Abbildung stammen aus der integrierten Anwendungshilfe.
