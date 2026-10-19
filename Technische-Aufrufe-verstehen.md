# Technische Aufrufe verstehen

[Alle Hilfethemen](Home)

Die Diagnose zeigt die letzten 100 technischen Aufrufe dieser Programmsitzung. Sie hilft, Fehler einzugrenzen, ohne Antragsdaten oder Schlüssel offenzulegen.

[![Technische Aufrufe mit getrenntem Kontext, verständlichem Ergebnis und optionalem Fehlercode.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/diagnostics.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/diagnostics.png)

Technische Aufrufe mit getrenntem Kontext, verständlichem Ergebnis und optionalem Fehlercode.

## Schritt für Schritt

1. Öffnen Sie „Diagnose“ und lesen Sie unter „Technische Aufrufe“ die gewünschte Aktion.
2. „Lokal“ kennzeichnet lokale Vorgänge wie die Prüfung des Speicherstatus. „API v2“ und „API v3“ zeigen den verwendeten API-Kontext an.
3. Das Ergebnis beschreibt den technischen Aufruf. „Erfolgreich“ bestätigt weder die fachliche Annahme eines Antrags noch einen abgeschlossenen Prozess. „Keine Aktion offen“ bedeutet, dass keine vorbereitete Aktion aussteht.
4. Bei einem Fehler öffnen Sie „Fehlercode anzeigen“. Notieren Sie Aktion, API, Version und Fehlercode für eine Fehlermeldung.
5. Bei Bedarf sehen Sie den Diagnosebericht vor dem Speichern durch. „Verlauf leeren“ entfernt nur die lokale Liste der technischen Aufrufe.

## Gut zu wissen

- Die Liste ist kein Event Log. Für den Transportstatus einer Einreichung oder Antwort verwenden Sie die Suche über Case ID, Submission ID oder Reply ID.
- Fachdaten, Secrets, Schlüssel, Dateinamen und Nachrichtenkennungen gehören nicht in einen öffentlichen Diagnosebericht.

[Weiter: Probleme verstehen und beheben](Probleme-verstehen-und-beheben)

Stand 0.1.0-alpha.1.
