# BPMN und Prozessnachrichten

[Alle Hilfethemen](Home)

BPMN-Dateien helfen dir, Prozessmodell- und Nachrichten-IDs auszuwählen, ohne sie von Hand zu übertragen. Das Werkzeug führt keine Prozess-Engine aus.

[![BPMN-Modell mit auswählbaren Nachrichtenbezügen und Suche nach unterstützenden Zustellpunkten.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/processes.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/processes.png)

BPMN-Modell mit auswählbaren Nachrichtenbezügen und Suche nach unterstützenden Zustellpunkten.

## Schritt für Schritt

1. Öffne „Prozesse“ und lade eine BPMN-Datei per Drag-and-drop oder Dateiauswahl. Das mitgelieferte Beispiel ist ausschließlich für fiktive Tests gedacht.
2. Wähle einen unterstützten Nachrichtenbezug direkt im Diagramm oder über die zugängliche Auswahlliste. Prüfe die ermittelte Prozessmodell-ID und Nachrichten-ID.
3. Suche nach TEST-Zustellpunkten, die diesen Nachrichtenbezug unterstützen. Wähle optional eine Region. Die Suche verwendet den aktuellen nativen Bearer-Zugang.
4. Übernimm einen passenden Zustellpunkt und den Nachrichtenbezug in den Versand. Prüfe die Zuordnung erneut in der Versandzusammenfassung.
5. Bei eingegangenen Prozessnachrichten kannst du den Nachrichtenbezug im geladenen BPMN-Modell anzeigen lassen. Antwortnachrichten müssen zum angebotenen Prozessbezug passen.

## Gut zu wissen

- Die Prozessfunktionen und Suche nach unterstützten Prozessnachrichten benötigen API v3.
- Nicht jedes beliebige BPMN-Element besitzt eine Nachrichten-ID. Bei fehlenden oder mehrdeutigen Zuordnungen wird kein Wert geraten.
- Ein Modell kann mehrere Referenzen enthalten. Vergleiche vor dem Senden stets Modell, Nachricht und Zielzustellpunkt.

[Weiter: Eigene Zustellpunkte verwalten](Eigene-Zustellpunkte-verwalten)

Stand 0.1.0-dev.9. Inhalt und Abbildung stammen aus der integrierten Anwendungshilfe.
