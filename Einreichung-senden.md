# Einreichung senden

[Alle Hilfethemen](Home)

Du bereitest zunächst Fachdaten und Anlagen vor. Erst die separate Bestätigung löst den Versand aus.

[![Eine fiktive Einreichung vorbereiten und vor dem Versand prüfen.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/send.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/send.png)

Eine fiktive Einreichung vorbereiten und vor dem Versand prüfen.

## Schritt für Schritt

1. Verbinde einen Onlinedienst-Zugang und trage den Zielzustellpunkt ein. Lade dessen Leistungen und wähle die passende Leistung und das Fachdatenformat.
2. Bei API v3 wähle außerdem den eigenen Absenderzustellpunkt. Dieser muss zu deinem Zugang gehören und passend eingerichtet sein.
3. Gib JSON oder XML ein, ziehe eine Datei in das Dateifeld oder verwende „Datei auswählen“. Fiktive Beispieldaten sind eine Starthilfe und müssen zu deinem Test angepasst werden.
4. Die Formularansicht zeigt Werte lesbar an. Über JSON-Struktur oder Quelltext kannst du technische Details vergleichen. Schema-Feldnamen und Beschreibungen werden angezeigt, wenn ein passendes Schema verfügbar ist; ansonsten bleiben Originalnamen sichtbar.
5. Füge bei Bedarf Anlagen hinzu. Prüfe Dateiname, Format und Größe. Entferne nicht benötigte Anlagen vor dem Vorbereiten.
6. Wenn du eine Antwort testen möchtest, aktiviere vor dem Versand das Antwortangebot und wähle das erlaubte Antwortschema.
7. Wähle „Versand vorbereiten“, prüfe die unveränderliche Zusammenfassung und bestätige den Versand. Bewahre Einreichungs- und Vorgangs-ID für die Nachverfolgung auf.

## Gut zu wissen

- Öffentliche Schemaquellen werden nur nach ausdrücklicher Freigabe geladen. Eigene lokale Schemata sind ebenfalls möglich.
- Bei „Ausgang ungewiss“ nicht einfach erneut senden. Nutze die bekannten IDs zur Event-Log-Prüfung, um doppelte Testnachrichten zu vermeiden.
- Die Vorgangsablage übernimmt den tatsächlich vorbereiteten Versandinhalt. Spätere Änderungen im Eingabefeld verändern diese Kopie nicht.

[Weiter: Antrag empfangen und prüfen](Antrag-empfangen-und-pruefen)

Stand 0.1.0-dev.9. Inhalt und Abbildung stammen aus der integrierten Anwendungshilfe.
