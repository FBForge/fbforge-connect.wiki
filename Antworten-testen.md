# Antworten testen

[Alle Hilfethemen](Home)

Eine Antwort benötigt ein beim ursprünglichen Versand angebotenes Antwortschema und den passenden nativen Schlüsselkontext.

[![Ein geprüfter Antrag bildet die Grundlage für eine separate Antwort.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/receive.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/receive.png)

Ein geprüfter Antrag bildet die Grundlage für eine separate Antwort.

## Schritt für Schritt

1. Senden Sie als Onlinedienst eine Einreichung mit aktiviertem Antwortangebot. Verwenden Sie für einen Test über Neustarts ein gespeichertes Profil und sichern Sie dessen Schlüsselzustand.
2. Öffnen und prüfen Sie den Antrag im Fachverfahren. Laden Sie im Antwortbereich das angebotene Antwortschema.
3. Erstellen Sie passende JSON- oder XML-Antwortdaten und ergänzen Sie bei Bedarf Anlagen. Bereiten Sie die Antwort vor, prüfen Sie die Zusammenfassung und bestätigen Sie den Versand separat.
4. Verbinden Sie wieder den ursprünglichen Onlinedienst-Zugang. Laden Sie die Antworten und prüfen Sie die gewünschte Antwort mit dem zu diesem Angebot gehörenden Schlüssel.
5. Nehmen Sie die Antwort nach Prüfung an oder lehnen Sie sie mit passendem Grund ab. Auch Antworten bleiben als lokale Kopien in der Vorgangsablage erhalten.

## Gut zu wissen

- Beliebige andere Schlüssel oder eine andere Sitzung ohne wiederhergestellten Antwortschlüssel können eine angebotene Antwort nicht entschlüsseln.
- Ein archivierter Antrag allein berechtigt nicht zum Antworten. Der aktuelle native Nachweis und die angebotenen Antwortmöglichkeiten müssen erneut ermittelt werden.
- Ungewisse Antwortversuche werden nicht automatisch wiederholt. Prüfen Sie zuerst den Event Log.

[Weiter: BPMN und Prozessnachrichten](BPMN-und-Prozessnachrichten)

Stand 0.1.0-alpha.1.rc.1. Inhalt und Abbildung stammen aus der integrierten Anwendungshilfe.
