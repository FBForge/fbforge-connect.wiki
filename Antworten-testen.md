# Antworten testen

[Alle Hilfethemen](Home)

Eine Antwort benötigt ein beim ursprünglichen Versand angebotenes Antwortschema und den passenden nativen Schlüsselkontext.

[![Ein geprüfter Antrag bildet die Grundlage für eine separate Antwort.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/receive.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/receive.png)

Ein geprüfter Antrag bildet die Grundlage für eine separate Antwort.

## Schritt für Schritt

1. Sende als Onlinedienst eine Einreichung mit aktiviertem Antwortangebot. Verwende für einen Test über Neustarts ein gespeichertes Profil und sichere dessen Schlüsselzustand.
2. Öffne und prüfe den Antrag im Fachverfahren. Lade im Antwortbereich das angebotene Antwortschema.
3. Erstelle passende JSON- oder XML-Antwortdaten und ergänze bei Bedarf Anlagen. Bereite die Antwort vor, prüfe die Zusammenfassung und bestätige den Versand separat.
4. Verbinde wieder den ursprünglichen Onlinedienst-Zugang. Lade die Antworten und prüfe die gewünschte Antwort mit dem zu diesem Angebot gehörenden Schlüssel.
5. Nimm die Antwort nach Prüfung an oder lehne sie mit passendem Grund ab. Auch Antworten bleiben als lokale Kopien in der Vorgangsablage erhalten.

## Gut zu wissen

- Beliebige andere Schlüssel oder eine andere Sitzung ohne wiederhergestellten Antwortschlüssel können eine angebotene Antwort nicht entschlüsseln.
- Ein archivierter Antrag allein berechtigt nicht zum Antworten. Der aktuelle native Nachweis und die angebotenen Antwortmöglichkeiten müssen erneut ermittelt werden.
- Ungewisse Antwortversuche werden nicht automatisch wiederholt. Prüfe zuerst den Event Log.

[Weiter: BPMN und Prozessnachrichten](BPMN-und-Prozessnachrichten)

Stand 0.1.0-dev.9. Inhalt und Abbildung stammen aus der integrierten Anwendungshilfe.
