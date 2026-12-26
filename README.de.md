[English](README.md) · [Русский](README.ru.md) · **Deutsch**

![VR Lab · SteamVR · Windows x64 · Alpha 10.66](assets/header.svg)

# VR Lab für SteamVR

**Ruckelt das Spiel bei höherer Auflösung?** Spiele zwei Minuten lang und prüfe, wann die GPU zu viel Zeit für ein Bild brauchte. Ändere eine Einstellung und vergleiche die Ergebnisse. Die Messwerte kannst du in VR direkt am Handgelenk ablesen.

**[↓ Für Windows x64 herunterladen · 29 MiB](https://github.com/kam79112-create/VR-LAB/releases/download/v1.0.0-alpha.10.66/VR_Lab_10.66_Windows.zip)**　·　[Versionshinweise](https://github.com/kam79112-create/VR-LAB/releases/tag/v1.0.0-alpha.10.66)　·　[SHA-256](https://github.com/kam79112-create/VR-LAB/releases/download/v1.0.0-alpha.10.66/SHA256SUMS.txt)　·　[Fehler melden oder Idee vorschlagen](https://github.com/kam79112-create/VR-LAB/issues/new/choose)

> **Öffentliche Alpha ohne digitale Signatur.** Vergleiche die SHA-256-Prüfsumme der ZIP-Datei. Lass den Windows-Schutz aktiviert. Die automatisch erstellten Quellcodearchive enthalten nur die Dateien dieser Projektseite.

[![Ein zweiminütiger Test läuft. Alle Screenshots zeigen die Desktop-App mit simulierten Messwerten.](assets/benchmark.png)](assets/benchmark.png)

*Ein zweiminütiger Test läuft. Alle Screenshots zeigen die Desktop-App mit simulierten Messwerten.*

## Dein erster Vergleich

1. Entpacke die Windows-ZIP und starte **Setup.exe**. Öffne ein Spiel in SteamVR und setze das Headset auf.
2. Wähle **Spieltest → Start • 2 Minuten**. Gib für den Vergleich die tatsächliche SteamVR-Skalierung und die Art der Bildübertragung an. Spiele wie gewohnt.
3. Lies die Auswertung und ändere eine Einstellung von Hand. Starte mit den neuen Werten einen weiteren Test in einer ähnlich anspruchsvollen Szene.
4. Wähle im Verlauf bei gedrückter Strg-Taste zwei Tests aus. Auch mehr Gegner oder eine andere Bildwiederholrate können das Ergebnis beeinflussen.

| [Ergebnis und Empfehlung](assets/result.png) | [Zwei Tests vergleichen](assets/history.png) |
| :--- | :--- |
| [![Ergebnis und Empfehlung](assets/result.png)](assets/result.png) | [![Zwei Tests vergleichen](assets/history.png)](assets/history.png) |

Bei 90 Hz aktualisiert sich das Bild alle **11,1 ms**. Vergleiche Spitzen in der GPU-Zeit mit Einbrüchen der Bildrate. **Compositor-FPS** beziehen sich auf den SteamVR-Compositor. Das Spiel kann weniger Bilder liefern.

- Unter **Übersicht → HUD einstellen** kannst du die Anzeige im Headset aktivieren. Schalte sie aus, wenn sie flackert oder stört.
- Der Testassistent erklärt die Messwerte auch ohne Sprachmodell. Optional kannst du Ollama lokal nutzen. Prüfe Empfehlungen mit einem weiteren Test.
- **Strg+K** öffnet die Werkzeugsuche. ADB ist optional und liefert bei unterstützten Headsets zusätzliche Sensordaten.

<details>
<summary>Live-Diagramme und Headset-Status</summary>

![Live-Diagramme und Headset-Status](assets/overview.png)

</details>

## Datenschutz

Du kannst lokal testen. Das Teilen ist freiwillig und die automatische Übermittlung ist zunächst deaktiviert. Der Pilotserver verknüpft Einsendungen über den Installationsschlüssel. Der erste geeignete Test zählt. Bis zu zwei weitere Tests präzisieren den Beitrag. Die Gruppenübersicht erscheint ab 30 passenden Installationen. Der Pilot ist auf 50 Schlüssel begrenzt.

GitHub-Issues sind öffentlich. Beschreibe deine Erwartung, das Ergebnis und dein Headset. Lass persönliche Angaben, Schlüssel, Rohberichte und Screenshots des gesamten Desktops weg.

[Datenschutz](PRIVACY.md#deutsch) · [Drittanbieter und Lizenzen](THIRD_PARTY.md) · [Fehler melden oder Idee vorschlagen](https://github.com/kam79112-create/VR-LAB/issues/new/choose)

---

Hier findest du Windows-Versionen und kannst Feedback geben. Der Quellcode der Anwendung bleibt privat.

© 2026 **Трикстер** · [VRLabTools](https://github.com/kam79112-create)
