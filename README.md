<p align="center">
  <img src="assets/logo.png" alt="Twitch Emote Bot Logo" width="128" height="128">
</p>

<h1 align="center">Twitch Emote Bot</h1>

<p align="center">
  Erkennt 7TV-Emotes im Twitch-Chat und reagiert automatisch darauf.<br>
  Am Anfang läuft er immer im sicheren <strong>Vorschau-Modus</strong>: Es wird nichts an Twitch gesendet, bis du Live-Senden bewusst einschaltest.
</p>

<p align="center">
  <a href="https://github.com/Jan7823/twitch-emote-bot-downloads/releases/latest/download/TwitchEmoteBot-Setup.exe">
    <img src="https://img.shields.io/badge/Windows-Download%20(.exe)-2ea44f?style=for-the-badge&logo=windows&logoColor=white" alt="Windows herunterladen">
  </a>
  <a href="https://github.com/Jan7823/twitch-emote-bot-downloads/releases/latest/download/TwitchEmoteBot-Android.apk">
    <img src="https://img.shields.io/badge/Android-Download%20(.apk)-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android herunterladen">
  </a>
</p>

<p align="center">
  <a href="https://github.com/Jan7823/twitch-emote-bot-downloads/releases">Alle Versionen und Änderungen (Releases)</a>
</p>

---

## Funktionen

- **Emote-Erkennung:** Erkennt 7TV-Emotes im Chat deines Kanals.
- **Vorschau-Modus:** Testen, ohne etwas zu senden.
- **Kanäle:** Favoriten, Verlauf und Kanal-Voreinstellungen. Alles pro Twitch-Konto gespeichert.
- **Blacklist und Whitelist:** Emotes ausschließen oder gezielt erlauben.
- **Live-Status:** Siehst du, welche Kanäle gerade live sind.
- **Updates in der App:** Die App prüft selbst, ob es eine neue Version gibt, und installiert sie auf Wunsch.
- **Beta-Kanal:** Optional früh neue Versionen testen.
- **Was ist neu?:** Nach jedem Update zeigt die App die Änderungen.

## Windows (PC)

1. Auf **Download (.exe)** oben klicken. Die Datei `TwitchEmoteBot-Setup.exe` wird geladen.
2. Die Datei doppelklicken und die Installation durchlaufen.
3. Windows zeigt eventuell *„Der Herausgeber ist unbekannt“*. Dann auf **Weitere Informationen** und **Trotzdem ausführen** klicken. Die App ist nicht digital signiert, deshalb erscheint diese Meldung.
4. App starten, auf **Mit Twitch verbinden** klicken und den angezeigten Code bei Twitch bestätigen.

## Android (Handy)

Eine Windows-Datei läuft nicht auf dem Handy. Dafür gibt es die Android-Version als APK:

1. Auf **Download (.apk)** oben klicken. Die Datei `TwitchEmoteBot-Android.apk` wird geladen.
2. Android fragt, ob Installationen aus dieser Quelle erlaubt sind. Das einmal bestätigen.
3. Die APK installieren und öffnen.

**Wichtig beim ersten Mal:** Wenn Android *„App nicht installiert“* meldet, obwohl du eine ältere Version hast, lag das an einer anderen Signatur. Dann die alte App einmal deinstallieren und die neue installieren. Lokale Einstellungen auf dem Handy gehen dabei verloren. Ab dieser Version funktionieren Updates ohne Deinstallation.

## Updates

| Plattform | Wie es funktioniert |
|-----------|---------------------|
| **PC** | Die App prüft selbst auf neue Versionen. Ein Update wird im Hintergrund geladen. Ein Klick auf die Benachrichtigung startet die App neu und installiert es. |
| **Android** | Die App prüft beim Start und über **Einstellungen → App-Updates**. Ein Klick auf **Installieren** lädt die APK und öffnet den Installer. |

- **Beta-Kanal:** In den Einstellungen einschalten, um Vorabversionen zu bekommen. Ausschalten, um nur stabile Versionen zu erhalten.
- **Deine Daten bleiben erhalten:** Kanäle, Einstellungen und die Twitch-Anmeldung bleiben bei Updates erhalten.

## Erste Schritte

1. **Anmelden:** Im Dashboard auf **Mit Twitch verbinden** tippen bzw. klicken. Du gibst dein Passwort nur bei Twitch ein, nie in der App.
2. **Kanal wählen:** Kanal suchen oder aus den Favoriten wählen.
3. **Vorschau-Test:** Den Test starten. Er simuliert Emote-Nachrichten und sendet nichts an Twitch.
4. **Live-Senden:** Erst wenn du sicher bist, Vorschau ausschalten. Die App fragt dafür nach einer Bestätigung.

## Sicherheit

- **Anmeldung über Twitch-Code** (Device Code Flow). Die App kennt dein Passwort nicht.
- **Kein Client-Secret in der App.** Die öffentliche Client-ID ist kein Geheimnis.
- **Verschlüsselte Speicherung:** Login-Daten liegen verschlüsselt auf deinem Gerät.
- **Sicherer Start:** Der Bot startet nach jedem Neustart gestoppt und im Vorschau-Modus.
- **Vollständiges Beenden:** Beim Schließen des PC-Fensters stoppt der Bot komplett.
- **Signierte Android-Updates:** Android-Updates werden nur mit demselben Schlüssel angenommen.

## Häufige Fragen

**Sendet der Bot ohne mein Wissen etwas?**
Nein. Im Vorschau-Modus wird nichts gesendet. Live-Senden musst du bewusst einschalten.

**Warum warnt Windows beim Installieren?**
Die App ist noch nicht digital signiert. Das ist unbedenklich, solange du die Datei von dieser Seite lädst.

**Mein Handy meldet „App nicht installiert“.**
Siehe Abschnitt Android oben: einmal deinstallieren, dann neu installieren.

**Wo finde ich, was sich geändert hat?**
In den [Releases](https://github.com/Jan7823/twitch-emote-bot-downloads/releases) oder direkt in der App unter **Was ist neu?**.
