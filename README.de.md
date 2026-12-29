# Darkenstein 3D VR

**[DarkensteinVR-0.1.2.zip herunterladen](https://github.com/WyldBitLabs/Darkenstein-3D-VR/releases/download/v0.1.2/DarkensteinVR-0.1.2.zip)** · [Versionshinweise](https://github.com/WyldBitLabs/Darkenstein-3D-VR/releases/tag/v0.1.2) · [English guide](README.md)

Du kannst zur Seite schauen und dabei die Tür mit der Pistole im Visier behalten. Diese kostenlose, inoffizielle PC-VR-Mod für [Darkenstein 3D](https://store.steampowered.com/app/2195910/) rendert für jedes Auge ein eigenes Bild. Beide Hände folgen den Controllern. Mit der rechten Hand zielst du unabhängig von deiner Blickrichtung. Menüs und Videos erscheinen auf einer virtuellen Leinwand.

| Mit rechts zielen | Zur MP40 wechseln | Vibration einstellen |
|:---:|:---:|:---:|
| [![Pistole und Hände](handgun.png)](handgun.png) | [![MP40 mit Hinweis zum Waffenwechsel](mp40.png)](mp40.png) | [![VR Settings mit 70 % Vibration](vr-settings.png)](vr-settings.png) |

*Aufnahmen aus einem Auge der Testversionen 0.1.1 und 0.1.2 mit simulierten Controllerpositionen. Die Szene mit der Pistole ist zusätzlich ausgeleuchtet.*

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
