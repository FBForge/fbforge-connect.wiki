# BPMN und Prozessnachrichten

[Alle Hilfethemen](Home)

BPMN-Dateien helfen Ihnen, Prozessmodell- und Nachrichten-IDs auszuwählen, ohne sie von Hand zu übertragen. Das Werkzeug führt keine Prozess-Engine aus.

[![BPMN-Modell mit auswählbaren Nachrichtenbezügen und Suche nach unterstützenden Destinations.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/processes.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/processes.png)

BPMN-Modell mit auswählbaren Nachrichtenbezügen und Suche nach unterstützenden Destinations.

## Schritt für Schritt

1. Öffnen Sie „Prozesse“ und laden Sie eine BPMN-Datei per Drag-and-drop oder Dateiauswahl. Das mitgelieferte Beispiel ist ausschließlich für fiktive Tests gedacht.
2. Wählen Sie einen unterstützten Nachrichtenbezug direkt im Diagramm oder über die zugängliche Auswahlliste. Prüfen Sie die ermittelte Prozessmodell-ID und Nachrichten-ID.
3. Suchen Sie nach TEST-Destinations, die diesen Nachrichtenbezug unterstützen. Wählen Sie optional eine Region. Die Suche verwendet den aktuellen nativen Bearer-Zugang.
4. Übernehmen Sie eine passende Destination und den Nachrichtenbezug in den Versand. Prüfen Sie die Zuordnung erneut in der Versandzusammenfassung.
5. Bei eingegangenen Prozessnachrichten können Sie den Nachrichtenbezug im geladenen BPMN-Modell anzeigen lassen. Antwortnachrichten müssen zum angebotenen Prozessbezug passen.

## Beispiele

### BPMN-Nachrichtenbezug

Ausschnitt zur Zuordnung in einem eigenen BPMN-Modell. Die fachlichen Kennungen müssen mit der empfangenden Destination vereinbart sein. Die BPMN-Element-ID BpmnMessage_1 ist keine FIT-Connect-Nachrichten-ID. Ein vollständiges fiktives Modell öffnen Sie über „Fiktiven Demo-Prozess öffnen“.

```xml
<bpmn:definitions xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL"
  xmlns:fc="urn:fit-connect:test-client:bpmn:1"
  targetNamespace="urn:mein-test" fc:processModelId="vereinbarte-modellkennung">
  <bpmn:message id="BpmnMessage_1" name="Nachforderung"
    fc:messageId="vereinbarte-nachrichtenkennung"
    fc:schemaUri="urn:de:test" fc:mimeType="application/json" />
</bpmn:definitions>
```

## Gut zu wissen

- Die Prozessfunktionen und Suche nach unterstützten Prozessnachrichten benötigen API v3.
- Nicht jedes beliebige BPMN-Element besitzt eine Nachrichten-ID. Bei fehlenden oder mehrdeutigen Zuordnungen wird kein Wert geraten.
- Ein Modell kann mehrere Referenzen enthalten. Vergleichen Sie vor dem Senden stets Modell, Nachricht und Ziel-Destination.

[Weiter: Eigene Destinations verwalten](Eigene-Destinations-verwalten)

Stand 0.1.0-alpha.1.
