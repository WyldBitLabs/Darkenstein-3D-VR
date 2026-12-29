# Darkenstein 3D VR

**[DarkensteinVR-0.1.2.zip herunterladen](https://github.com/WyldBitLabs/Darkenstein-3D-VR/releases/download/v0.1.2/DarkensteinVR-0.1.2.zip)** · [Versionshinweise](https://github.com/WyldBitLabs/Darkenstein-3D-VR/releases/tag/v0.1.2) · [English guide](README.md)

Halte die Pistole auf die Tür gerichtet und drehe den Kopf, um den Gang im Blick zu behalten. Diese kostenlose, inoffizielle OpenXR-Mod bringt [Darkenstein 3D](https://store.steampowered.com/app/2195910/) in die PC-VR-Brille. Jedes Auge sieht ein eigenes Bild und beide Hände bewegen sich unabhängig voneinander.

## Features

### Hände, Arme und Waffenhaltung

| M9 · Die Finger umschließen den Griff | MP40 · Die linke Hand bleibt frei |
|:---:|:---:|
| [![M9 von der Seite mit rechtem Zeigefinger am Abzug und geöffneter linker Hand](handgun.png)](handgun.png) | [![MP40 in der rechten Hand und unabhängig angehobener linker Arm](mp40-grip.png)](mp40-grip.png) |

*Aufnahmen aus einem Auge der Testversion 0.1.1 mit simulierten Controllerpositionen. Zusätzliches Licht macht die Griffhaltung besser sichtbar.*

- **Beide Hände sind sichtbar.** Jede Hand folgt ihrem eigenen Controller, auch wenn du unbewaffnet bist. Während du rechts die M9 oder die MP40 hältst, kannst du die linke Hand unabhängig heben, drehen und schließen.
- **Angepasste Griffhaltung.** Für M9 und MP40 ist die Position der Waffe in der rechten Hand einzeln abgestimmt. Die Finger umschließen den Griff und der Zeigefinger bewegt sich beim Abdrücken. Änderst du die Waffengröße, passt sich die Größe der Hand am Griff mit an.
- **Die Arme bewegen sich mit.** Die Mod nutzt das originale Armmodell des Spiels. Aus der Position von Kopf und Händen berechnet sie, wo Schultern und Ellenbogen sitzen. Beim Ausstrecken folgen die Ärmel der Bewegung. Verliert ein Controller das Tracking, sinkt der betreffende Arm ab.

### Zielen, Vibration und Menüs

- **Schüsse folgen dem Lauf.** Du zielst unabhängig von deiner Blickrichtung. Ein optionaler Zielpunkt zeigt, wohin der Lauf weist. Kommst du mit der Mündung einer Wand zu nahe, weichen Waffe und Hand gemeinsam zurück.
- **Jeder Schuss hat einen eigenen Impuls.** Auf unterstützten Controllern spürst du bei der M9 einen längeren Impuls als bei der MP40. Bei Dauerfeuer folgen kurze Impulse aufeinander. Bei leerem Magazin und beim Waffenwechsel bleibt die Vibration aus.
- **Passende Tastenhinweise im Spiel.** Bei Gesprächen, der Wahl des Schwierigkeitsgrads und beim Schließen von Berichten siehst du die jeweilige Controllertaste. Beim Lesen verschwindet der Menüzeiger. Sobald du eine zweite Waffe aufnimmst, erscheint ein [Hinweis zum Waffenwechsel](mp40.png).
- **18 VR-Einstellungen im Pausenmenü.** Menüs und Videos erscheinen auf einer virtuellen Leinwand. Die Vorschau zeigt dir Änderungen an der Leinwand oder direkt in der Spielszene. Drehung, Waffengröße, Zielwinkel, HUD und [Vibrationsstärke](vr-settings.png) stellst du im Spiel ein.

## Installation und Start

Du brauchst das Steam-Spiel für **Windows x64**, Direct3D 11, eine aktive OpenXR-Laufzeit und zwei Bewegungscontroller. Die öffentliche Beta ist für Steam-Build **26164582** ausgelegt. Eine Quest verbindest du mit einem VR-fähigen PC, zum Beispiel über Virtual Desktop mit VDXR.

1. Schließe das Spiel. Klicke in deiner Steam-Bibliothek mit der rechten Maustaste auf **Darkenstein 3D → Verwalten → Lokale Dateien durchsuchen**.
2. Entpacke den **gesamten Inhalt** der [Mod-ZIP](https://github.com/WyldBitLabs/Darkenstein-3D-VR/releases/download/v0.1.2/DarkensteinVR-0.1.2.zip) neben `Darkenstein3D.exe`. Dort sollten danach `BepInEx`, `dotnet`, `doorstop_config.ini` und `winhttp.dll` liegen. Der Loader ist enthalten. Falls andere Mods diese Dateien nutzen, sichere die Installation und verwende einen unveränderten Spielordner.
3. Verbinde die Brille und wähle in Steam **Spielen**. Beim ersten Start benötigt BepInEx etwas Zeit und Internetzugang, um die Bibliotheken einzurichten.
4. Schaue geradeaus und **klicke beide Sticks gleichzeitig** zum Zentrieren. Zeige mit der rechten Hand auf einen Menüpunkt und drücke kurz den rechten Abzug. Lass beim Wechsel ins Spiel alle Tasten und Sticks los.

## Quest-Steuerung

| Eingabe | Aktion |
|---|---|
| Linker Stick | In Blickrichtung und seitwärts gehen |
| Rechter Stick links / rechts | Drehen, zunächst in 30°-Schritten |
| Rechter Stick hoch / runter | Nächste / vorherige Waffe. Vor dem nächsten Wechsel zur Mitte zurückkehren lassen. |
| Rechter Abzug | Schießen oder im Menü auswählen und Regler ziehen |
| Rechter Griff | Türen öffnen, Schalter bedienen oder Gespräch beginnen |
| A | Treten, bestätigen oder im Gespräch weiterblättern |
| B | Ducken, Intro überspringen, Bericht schließen, ablehnen oder zurück |
| X / Y | Nachladen / Licht umschalten |
| Linker Abzug | Gewählten Gegenstand einsetzen |
| Linken / rechten Stick einzeln klicken | Gegenstand wechseln / Power-up aktivieren |
| Linker Griff | Pause oder Fortsetzen |
| Y in der Pause | **VR Settings** öffnen |

**MP40 gefunden?** Warte, bis die Waffe bereit ist. Kippe den rechten Stick kurz nach oben oder unten, ohne ihn zu klicken. Halten löst nur einen Wechsel aus. In Menüs scrollst du mit demselben Stick durch Listen.

## VR-Einstellungen

Pausiere mit dem linken Griff und drücke **Y**. Ändere Werte mit dem rechten Abzug. Halte **X** für eine Vorschau der Szene oder **Y** für die Leinwand. Mit **B** kommst du zurück.

- Unter **View & weapons → Weapon vibration** stellst du die Vibration pro Schuss für die rechte Hand in Zehnerschritten von 0 bis 100 % ein. Voreingestellt sind **60 %**. Bei jeder Änderung über null gibt es einen Testimpuls, sofern deine Laufzeit Vibration unterstützt. Mit 0 % schaltest du sie aus.
- Unter **Movement** wählst du stufenweise oder fließende Drehungen. **Video** regelt Auflösung, HUD-Größe, Augenhöhe und Weltmaßstab. Mit **Pointer → Aim pitch** passt du den Zielwinkel an.

Die Mod speichert deine Einstellungen automatisch unter `BepInEx/config/at.wyldbitlabs.darkensteinvr.cfg`.

## Teststand und Hilfe

Die Tests mit simulierter OpenXR-Eingabe umfassten die ersten beiden Level, Berichte, M9, MP40, Pause und Fortsetzen. Die Vibrationssignale kamen in der Simulation an. Die spürbare Stärke am Controller, spätere Waffen und Sondersequenzen sind noch offen. Die Steuerung ist für Rechtshänder ausgelegt. Du lädst per Taste nach. Die freie Hand rastet an langen Waffen nicht automatisch ein.

- **Bild nur am Monitor?** Prüfe die OpenXR-Verbindung und drücke **F9** für einen neuen Versuch. Bei aktiver VR wechselt F9 zum Monitor. **F8** zentriert die Sicht und **F4** schaltet die Leinwand um.
- **Mod entfernen** — Schließe das Spiel und verschiebe `BepInEx/plugins/DarkensteinVR` aus dem Spielordner. Behalte gemeinsam genutzte Loader-Dateien und deine Einstellungen.
- **[Fehler melden](https://github.com/WyldBitLabs/Darkenstein-3D-VR/issues)** — Nenne Brille, Laufzeit, Mod-Version, Level und die Schritte bis zum Fehler. Entferne persönliche Pfade aus Auszügen von `BepInEx/LogOutput.log`.

## Mitwirkende und Weitergabe

Danke an King-EJ für das [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) und an Astien für die OpenXR-Brücke. Die ZIP enthält [BepInEx](https://github.com/BepInEx/BepInEx) und Unity Doorstop. Die Brücke darf nur kostenlos und nicht kommerziell genutzt und weitergegeben werden. Monetarisierte Inhalte sind ausgeschlossen. Lass die Lizenztexte, Hinweise und Bibliotheksquellen im Paket. Einzelheiten stehen in `BepInEx/plugins/DarkensteinVR/THIRD_PARTY.md`. Das Spiel ist separat erhältlich.
