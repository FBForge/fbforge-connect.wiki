# Probleme verstehen und beheben

[Alle Hilfethemen](Home)

Fehlermeldungen erklären den nächsten sinnvollen Schritt. Wiederholen Sie einen Schreibvorgang nicht unüberlegt.

[![Der Empfang zeigt fehlende Schlüssel und Prüfhinweise direkt am Antrag.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/receive.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/receive.png)

Der Empfang zeigt fehlende Schlüssel und Prüfhinweise direkt am Antrag.

## Schritt für Schritt

1. „Key missing“: Laden Sie am ausgewählten Zustellpunkt einen passenden privaten Entschlüsselungsschlüssel. Ein öffentlicher JWK allein reicht nicht.
2. Schlüssel abgewiesen: Vergleichen Sie Zustellpunkt, Verwendungszweck und aktuelle Schlüsselregistrierung. Alte Nachrichten können einen früheren privaten Schlüssel benötigen.
3. Schema nicht verfügbar: Prüfen Sie die Schema-URI in den Metadaten. Erlauben Sie bei Bedarf öffentliche Quellen oder laden Sie ein lokales Schema mit passender absoluter $id.
4. Zugriff verweigert: Prüfen Sie Client-Rolle, API-Version und Zugehörigkeit des Zustellpunkts. Ein fremder Zustellpunkt wird durch seine ID nicht zu Ihrem eigenen.
5. Lokaler Speicher voll oder nicht verfügbar: Geben Sie Speicherplatz frei beziehungsweise löschen Sie nicht benötigte Vorgangskopien. Bei aktivierter Aufbewahrung wird ohne erfolgreiche Sicherung keine neue Empfangsbestätigung gesendet.
6. Bei einem unerwarteten Fehler öffnen Sie „Diagnose“, prüfen Sie den lokalen Anwendungskern und sehen Sie den Diagnosebericht vor dem Speichern an.

## Gut zu wissen

- Diagnoseberichte enthalten nur freigegebene technische Angaben. Fachdaten, Secrets, Schlüssel, Dateinamen und Nachrichtenkennungen werden nicht aufgenommen.
- Teilen Sie keine Secrets oder privaten Schlüssel in öffentlichen GitHub-Issues oder Screenshots. Für Fehlermeldungen reichen zunächst Version, API, Aktion und freigegebener Fehlercode.
- Ausführliche Informationen zu FIT-Connect, Schnittstellen und Schemakonventionen finden Sie in der offiziellen Dokumentation des Dienstes.

[Weiter: Tastatur und Lesbarkeit](Tastatur-und-Lesbarkeit)

Stand 0.1.0-alpha.1.rc.1. Inhalt und Abbildung stammen aus der integrierten Anwendungshilfe.
