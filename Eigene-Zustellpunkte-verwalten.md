# Eigene Zustellpunkte verwalten

[Alle Hilfethemen](Home)

Mit API v3 kannst du eigene TEST-Zustellpunkte anlegen und deren Konfiguration verwalten. Änderungen benötigen die passenden Rechte deines Fachverfahren-Zugangs.

[![Verwaltung eigener TEST-Zustellpunkte mit getrennten Vorbereitungs- und Bestätigungsschritten.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/destinations.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/destinations.png)

Verwaltung eigener TEST-Zustellpunkte mit getrennten Vorbereitungs- und Bestätigungsschritten.

## Schritt für Schritt

1. Verbinde ein gespeichertes Fachverfahren-Profil mit API v3 und öffne „Zustellpunkte“.
2. Lade einen eigenen Zustellpunkt oder bereite die Anlage eines neuen Testzustellpunkts vor.
3. Für verschlüsselte Nachrichten erzeuge lokale Testschlüssel beziehungsweise wähle ein erzeugtes Schlüsselpaket. Die Schlüssel müssen vor einer Registrierung sicher im Profil gespeichert sein.
4. Prüfe Typ, Bezeichnung, Leistungen und Schemainformationen. Bereite die Änderung vor und lies die Zusammenfassung, bevor du sie bestätigst.
5. Übernimm die eigenen Schlüssel anschließend für den Empfang und sende einen kleinen fiktiven Testantrag an den neuen Zustellpunkt.
6. Bei einem Schlüsselwechsel nutze den vorgesehenen Rotationsablauf. Entferne alte Schlüssel erst, wenn keine entsprechenden Nachrichten mehr entschlüsselt werden müssen.

## Gut zu wissen

- Ein Zustellpunkt kann existieren, obwohl der Bestätigungsschritt unterbrochen wurde. Bei ungewissem Ausgang zuerst abgleichen, statt einen weiteren Zustellpunkt anzulegen.
- Vorbereitungen und Bestätigungen gelten nur kurz und für genau die gezeigte Konfiguration.
- Aufräumaktionen verändern TEST-Ressourcen. Prüfe Auswahl und Folgen. Das Leeren der lokalen Vorgangsablage ist davon unabhängig.

[Weiter: Event Log und Nachverfolgung](Event-Log-und-Nachverfolgung)

Stand 0.1.0-dev.9. Inhalt und Abbildung stammen aus der integrierten Anwendungshilfe.
