# Twitch Emote Bot

Erkennt 7TV-Emotes im Twitch-Chat und reagiert automatisch darauf. Standardmäßig läuft er im sicheren Vorschau-Modus, es wird also nichts gesendet, bis du Live-Senden bewusst einschaltest.

## Herunterladen

[![Windows herunterladen](https://img.shields.io/badge/Windows-Download%20(.exe)-2ea44f?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Jan7823/twitch-emote-bot-downloads/releases/latest/download/TwitchEmoteBot-Setup.exe)

Alle Versionen und Änderungen: [Releases](https://github.com/Jan7823/twitch-emote-bot-downloads/releases)

### Windows (PC)

1. Auf den grünen Button oben klicken. Die Datei `TwitchEmoteBot-Setup.exe` wird heruntergeladen.
2. Die Datei doppelklicken und installieren.
3. Windows zeigt eventuell "Der Herausgeber ist unbekannt". Dann auf **Weitere Informationen** und **Trotzdem ausführen** klicken. Die App ist nicht digital signiert, daher erscheint diese Meldung.
4. App starten, auf **Mit Twitch verbinden** klicken und den angezeigten Code bei Twitch bestätigen.

### Handy (Android)

Eine Windows-Datei (.exe) läuft nicht auf dem Handy. Dafür gibt es die Android-Version als APK:

1. Auf dem Handy diesen Link öffnen: [TwitchEmoteBot-Android.apk](https://github.com/Jan7823/twitch-emote-bot-downloads/releases/latest/download/TwitchEmoteBot-Android.apk)
2. Android fragt, ob du Installationen aus dieser Quelle erlauben willst. Das einmal bestätigen.
3. Die APK installieren und öffnen.

**Updates auf Android:** Die neue APK aus dem neuesten Release laden und wie beim ersten Mal darüber installieren. Deine Einstellungen bleiben erhalten. Eine automatische Update-Funktion gibt es auf dem Handy noch nicht.

## Updates

- **PC:** Die App sucht selbst nach neuen Versionen und lädt sie im Hintergrund. Sobald sie fertig ist, erscheint eine Benachrichtigung. Ein Klick darauf startet die App neu und installiert das Update. Wenn du die App einfach schließt, wird das Update beim Beenden installiert.
- **Einmalig:** Die Version mit automatischem Update musst du einmal von dieser Seite herunterladen und installieren. Danach kommen Updates automatisch.
- **Deine Daten bleiben erhalten:** Kanäle, Einstellungen und die Twitch-Anmeldung bleiben bei Updates erhalten.

## Erste Schritte

1. **Anmelden:** Im Dashboard auf *Mit Twitch verbinden* klicken. Du gibst dein Passwort nur bei Twitch ein, nie in der App.
2. **Kanal wählen:** Oben in der Leiste den Kanal wählen oder suchen.
3. **Vorschau-Test:** Den Test starten. Er simuliert Emote-Nachrichten und sendet nichts an Twitch.

## Sicherheit

- Anmeldung über Twitch-Code (Device Code Flow). Die App kennt dein Passwort nicht.
- Kein Client-Secret in der App. Die öffentliche Client-ID ist kein Geheimnis.
- Login-Daten werden verschlüsselt auf deinem Gerät gespeichert.
- Der Bot startet nach jedem Start gestoppt und im Vorschau-Modus. Live-Senden muss bestätigt werden.
- Beim Schließen des Fensters beendet sich der Bot vollständig.
