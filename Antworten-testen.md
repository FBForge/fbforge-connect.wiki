# Antworten testen

[Alle Hilfethemen](Home)

Eine Antwort benötigt ein beim ursprünglichen Versand angebotenes Antwortschema und den passenden nativen Schlüsselkontext.

[![Ein geprüfter Antrag bildet die Grundlage für eine separate Antwort.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/replies.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/replies.png)

Ein geprüfter Antrag bildet die Grundlage für eine separate Antwort.

## Schritt für Schritt

1. Senden Sie als Onlinedienst eine Einreichung mit aktiviertem Antwortangebot. Verwenden Sie für einen Test über Neustarts ein gespeichertes Profil und sichern Sie dessen Schlüsselzustand.
2. Öffnen und prüfen Sie den Antrag im Fachverfahren. Laden Sie im Antwortbereich das angebotene Antwortschema.
3. Erstellen Sie passende JSON- oder XML-Antwortdaten und ergänzen Sie bei Bedarf Anlagen. Bereiten Sie die Antwort vor, prüfen Sie die Zusammenfassung und bestätigen Sie den Versand separat.
4. Verbinden Sie wieder den ursprünglichen Onlinedienst-Zugang. Laden Sie die Antworten und prüfen Sie die gewünschte Antwort mit dem zu diesem Angebot gehörenden Schlüssel.
5. Nehmen Sie die Antwort nach Prüfung an oder lehnen Sie sie mit passendem Grund ab. Auch Antworten bleiben als lokale Kopien in der Vorgangsablage erhalten.

## Beispiele

### JSON-Antwort

Für das unten gezeigte Testschema. Eine Antwort bestätigt noch nicht die Annahme der ursprünglichen Einreichung.

```json
{
  "status": "erhalten"
}
```

### JSON-Antwortschema

Speichern Sie dieses Schema als JSON-Datei. Bieten Sie beim ursprünglichen Versand urn:de:test mit application/json an. Eine URN ist eine Kennung und keine Downloadadresse. Laden Sie das Schema bei Bedarf lokal, bevor Sie die Antwortdaten prüfen.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:de:test",
  "title": "Testantwort",
  "type": "object",
  "properties": {
    "status": {
      "type": "string",
      "enum": [
        "erhalten",
        "in_bearbeitung",
        "abgeschlossen"
      ]
    }
  },
  "required": [
    "status"
  ],
  "additionalProperties": false
}
```

## Gut zu wissen

- Beliebige andere Schlüssel oder eine andere Sitzung ohne wiederhergestellten Antwortschlüssel können eine angebotene Antwort nicht entschlüsseln.
- Ein archivierter Antrag allein berechtigt nicht zum Antworten. Der aktuelle native Nachweis und die angebotenen Antwortmöglichkeiten müssen erneut ermittelt werden.
- Ungewisse Antwortversuche werden nicht automatisch wiederholt. Prüfen Sie zuerst den Event Log.

[Weiter: BPMN und Prozessnachrichten](BPMN-und-Prozessnachrichten)

Stand 0.1.0-alpha.1.
