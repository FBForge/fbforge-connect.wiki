# Eigene Zustellpunkte verwalten

[Alle Hilfethemen](Home)

Mit API v3 können Sie eigene TEST-Zustellpunkte anlegen und deren Konfiguration verwalten. Änderungen benötigen die passenden Rechte Ihres Fachverfahren-Zugangs.

[![Verwaltung eigener TEST-Zustellpunkte mit getrennten Vorbereitungs- und Bestätigungsschritten.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/destinations.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/destinations.png)

Verwaltung eigener TEST-Zustellpunkte mit getrennten Vorbereitungs- und Bestätigungsschritten.

## Schritt für Schritt

1. Verbinden Sie ein gespeichertes Fachverfahren-Profil mit API v3 und öffnen Sie „Zustellpunkte“.
2. Laden Sie einen eigenen Zustellpunkt oder bereiten Sie die Anlage eines neuen Testzustellpunkts vor.
3. Für verschlüsselte Nachrichten erzeugen Sie lokale Testschlüssel beziehungsweise wählen Sie ein erzeugtes Schlüsselpaket. Die Schlüssel müssen vor einer Registrierung sicher im Profil gespeichert sein.
4. Prüfen Sie Typ, Bezeichnung, Leistungen und Schemainformationen. Bereiten Sie die Änderung vor und lesen Sie die Zusammenfassung, bevor Sie sie bestätigen.
5. Übernehmen Sie die eigenen Schlüssel anschließend für den Empfang und senden Sie einen kleinen fiktiven Testantrag an den neuen Zustellpunkt.
6. Bei einem Schlüsselwechsel nutzen Sie den vorgesehenen Rotationsablauf. Entfernen Sie alte Schlüssel erst, wenn keine entsprechenden Nachrichten mehr entschlüsselt werden müssen.

## Gut zu wissen

- Ein Zustellpunkt kann existieren, obwohl der Bestätigungsschritt unterbrochen wurde. Bei ungewissem Ausgang zuerst abgleichen, statt einen weiteren Zustellpunkt anzulegen.
- Vorbereitungen und Bestätigungen gelten nur kurz und für genau die gezeigte Konfiguration.
- Aufräumaktionen verändern TEST-Ressourcen. Prüfen Sie Auswahl und Folgen. Das Leeren der lokalen Vorgangsablage ist davon unabhängig.

[Weiter: Event Log und Nachverfolgung](Event-Log-und-Nachverfolgung)

Stand 0.1.0-alpha.1.rc.1. Inhalt und Abbildung stammen aus der integrierten Anwendungshilfe.
