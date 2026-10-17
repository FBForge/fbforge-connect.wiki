# Vorgänge und Aufbewahrung

[Alle Hilfethemen](Home)

Die Vorgangsübersicht macht aus einzelnen Abrufen einen nachvollziehbaren Arbeitsverlauf. Sie ist ein lokaler Lesespeicher und keine zweite Server-Inbox.

[![Ein lokal wieder geöffneter Antrag mit Formularansicht, Anlagen und getrennten Aktionen.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/cases.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/cases.png)

Ein lokal wieder geöffneter Antrag mit Formularansicht, Anlagen und getrennten Aktionen.

## Schritt für Schritt

1. Öffne „Vorgänge“ und verbinde das gewünschte Profil. Die Liste enthält die Nachrichten dieses Zugangs und dieser API.
2. Suche nach Titel, Vorgangs-ID, Einreichungs-ID, Antwort-ID oder Zustellpunkt. Filtere bei Bedarf nach „Empfangen“ oder „Gesendet“.
3. Klicke auf einen Titel. Fachdaten und Anlagen sind direkt im Detail lesbar. Mehrere Nachrichten mit derselben echten Vorgangs-ID lassen sich über die Suche zusammen betrachten.
4. Standardmäßig werden Kopien automatisch nur in der laufenden Anwendung gehalten. Ein Profilwechsel entfernt sie nicht. Verbinde denselben Zugang erneut, um sie wieder zu sehen.
5. Wenn du sie nach einem Neustart weiter brauchst, aktiviere „Vorgänge für dieses gespeicherte Profil dauerhaft aufbewahren“. Vorhandene und neue Kopien werden dann mit deinem Windows-Benutzerkonto verschlüsselt.
6. „Löschen“ entfernt genau eine lokale Kopie. „Verlauf leeren“ fragt nach und löscht alle lokalen Kopien des aktuellen Profils und der aktuellen API. Auf dem TEST-Server wird dadurch nichts geändert.
7. Zum Antworten oder erneuten technischen Prüfen wähle „Im Empfang erneut prüfen / antworten“. Dafür sind eine aktuelle Sitzung und ein erneut abrufbarer Antrag erforderlich.

## Gut zu wissen

- Unbekannte Versand-IDs werden nicht erfunden. Ein ungewisser Versuch hat eine eigene lokale Kennung und bleibt als ungewiss erkennbar.
- Gespeicherte Prüfergebnisse sind historisch. Frühere Freigaben oder Empfangsnachweise werden beim Neustart nicht als aktuelle Berechtigung wiederhergestellt.
- Wenn du dauerhaftes Speichern ausschaltest, bleiben bereits gespeicherte Kopien bis zum Löschen erhalten. Neue Kopien bleiben nur in der Sitzung.
- Grenzen: 100 Sitzungskopien und 128 MiB Gesamtinhalt je Anwendung; maximal 256 MiB geschützter Speicher je gespeichertem Profil und API. Es werden keine alten Vorgänge stillschweigend verdrängt. Bei vollem Speicher lösche nicht benötigte Kopien.
- Lokales Löschen ist kein garantiertes physisches Überschreiben von SSDs oder Betriebssystem-Sicherungen. Exportierte Originaldateien verwaltest du selbst.

[Weiter: PDF, Bilder und Dateien](PDF-Bilder-und-Dateien)

Stand 0.1.0-dev.9. Inhalt und Abbildung stammen aus der integrierten Anwendungshilfe.
