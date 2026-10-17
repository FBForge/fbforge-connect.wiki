# Verbinden und Profile

[Alle Hilfethemen](Home)

Ein Profil bündelt einen TEST-Zugang und seine API-Version. Gespeicherte Profile ersparen die erneute Eingabe nach einem Neustart.

[![Verbindungsdialog für den TEST-Zugang und die optionale Profilspeicherung. Zugangsdaten werden in der Anleitung nicht gezeigt.](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/profiles.png)](https://raw.githubusercontent.com/wiki/FBForge/fbforge-connect/images/profiles.png)

Verbindungsdialog für den TEST-Zugang und die optionale Profilspeicherung. Zugangsdaten werden in der Anleitung nicht gezeigt.

## Schritt für Schritt

1. Öffnen Sie „Verbinden“. Für einen einmaligen Test lassen Sie das Speichern ausgeschaltet.
2. Für wiederkehrende Tests aktivieren Sie das Speichern und vergeben Sie einen verständlichen Namen, zum Beispiel „Musterfachverfahren v3“.
3. Prüfen Sie vor dem Verbinden, ob Zugang und API-Version zu Ihrem Test passen. Die Berechtigungen Ihres Zugangs bestimmen die verfügbaren Funktionen.
4. Unter den gespeicherten Profilen können Sie einen Zugang wieder öffnen, umbenennen, aktualisieren oder entfernen.
5. Speichern Sie Schlüsseländerungen im Profil und beachten Sie Hinweise auf ausstehende Sicherungen. Bewahren Sie zusätzlich eine eigene sichere Schlüsselsicherung auf.

## Gut zu wissen

- Dauerhafte Profile und private Schlüssel werden auf Windows mit dem Benutzerkonto verschlüsselt. Es gibt keinen unverschlüsselten Ersatzspeicher.
- Beim Entfernen eines gespeicherten Profils werden auch dessen dauerhaft gespeicherte Vorgangskopien gelöscht.
- Profil-Sicherungen sind verschlüsselt und an das Windows-Benutzerkonto gebunden. Sie sind kein allgemeiner Export für andere Rechner oder Benutzer.
- Ein Profil-Backup enthält keine Vorgangsablage. Die Aufbewahrung von Vorgängen wird separat eingeschaltet.

[Weiter: Einreichung senden](Einreichung-senden)

Stand 0.1.0-alpha.1.rc.1. Inhalt und Abbildung stammen aus der integrierten Anwendungshilfe.
