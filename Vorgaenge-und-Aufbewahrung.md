# Vorgänge und Aufbewahrung

[Alle Hilfethemen](Home)

Die Vorgangsübersicht macht aus einzelnen Abrufen einen nachvollziehbaren Arbeitsverlauf. Sie ist ein lokaler Lesespeicher und keine zweite Server-Inbox.

[![Ein lokal wieder geöffneter Antrag mit Formularansicht, Anlagen und getrennten Aktionen.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/cases.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/cases.png)

Ein lokal wieder geöffneter Antrag mit Formularansicht, Anlagen und getrennten Aktionen.

## Schritt für Schritt

1. Öffnen Sie „Vorgänge“ und verbinden Sie das gewünschte Profil. Die Liste enthält die Nachrichten dieses Zugangs und dieser API.
2. Suchen Sie nach Titel, Vorgangs-ID, Einreichungs-ID, Antwort-ID oder Zustellpunkt. Filtern Sie bei Bedarf nach „Empfangen“ oder „Gesendet“.
3. Klicken Sie auf einen Titel. Fachdaten und Anlagen sind direkt im Detail lesbar. Mehrere Nachrichten mit derselben echten Vorgangs-ID lassen sich über die Suche zusammen betrachten.
4. Standardmäßig werden Kopien automatisch nur in der laufenden Anwendung gehalten. Ein Profilwechsel entfernt sie nicht. Verbinden Sie denselben Zugang erneut, um sie wieder zu sehen.
5. Wenn Sie die Kopien nach einem Neustart weiterhin benötigen, aktivieren Sie „Vorgänge für dieses gespeicherte Profil dauerhaft aufbewahren“. Vorhandene und neue Kopien werden dann mit Ihrem Windows-Benutzerkonto verschlüsselt.
6. „Löschen“ entfernt genau eine lokale Kopie. „Verlauf leeren“ fragt nach und löscht alle lokalen Kopien des aktuellen Profils und der aktuellen API. Auf dem TEST-Server wird dadurch nichts geändert.
7. Zum Antworten oder erneuten technischen Prüfen wählen Sie „Im Empfang erneut prüfen / antworten“. Dafür sind eine aktuelle Sitzung und ein erneut abrufbarer Antrag erforderlich.

## Gut zu wissen

- Unbekannte Versand-IDs werden nicht erfunden. Ein ungewisser Versuch hat eine eigene lokale Kennung und bleibt als ungewiss erkennbar.
- Gespeicherte Prüfergebnisse sind historisch. Frühere Freigaben oder Empfangsnachweise werden beim Neustart nicht als aktuelle Berechtigung wiederhergestellt.
- Wenn Sie dauerhaftes Speichern ausschalten, bleiben bereits gespeicherte Kopien bis zum Löschen erhalten. Neue Kopien bleiben nur in der Sitzung.
- Grenzen: 100 Sitzungskopien und 128 MiB Gesamtinhalt je Anwendung; maximal 256 MiB geschützter Speicher je gespeichertem Profil und API. Es werden keine alten Vorgänge stillschweigend verdrängt. Bei vollem Speicher löschen Sie nicht benötigte Kopien.
- Lokales Löschen ist kein garantiertes physisches Überschreiben von SSDs oder Betriebssystem-Sicherungen. Exportierte Originaldateien verwalten Sie selbst.

[Weiter: PDF, Bilder und Dateien](PDF-Bilder-und-Dateien)

Stand 0.1.0-alpha.1.rc.1. Inhalt und Abbildung stammen aus der integrierten Anwendungshilfe.
