**English** · [Русский](README.ru.md) · [Deutsch](README.de.md)

![VR Lab · SteamVR · Windows x64 · Alpha 10.66](assets/header.svg)

# VR Lab for SteamVR

**Did higher resolution cost you smoothness?** Play for two minutes, check when the GPU fell behind and compare a second run with one setting changed. You can watch the numbers on your wrist without taking off your headset.

**[↓ Download for Windows x64 · 29 MiB](https://github.com/kam79112-create/VR-LAB/releases/download/v1.0.0-alpha.10.66/VR_Lab_10.66_Windows.zip)**　·　[Release notes](https://github.com/kam79112-create/VR-LAB/releases/tag/v1.0.0-alpha.10.66)　·　[SHA-256](https://github.com/kam79112-create/VR-LAB/releases/download/v1.0.0-alpha.10.66/SHA256SUMS.txt)　·　[Report a bug or suggest an idea](https://github.com/kam79112-create/VR-LAB/issues/new/choose)

> **Unsigned public alpha.** Check the ZIP against the published SHA-256. Keep Windows protection enabled. The automatic GitHub source archives contain this documentation only.

[![A two-minute run in progress. All screenshots show the desktop app with simulated readings.](assets/benchmark.png)](assets/benchmark.png)

*A two-minute run in progress. All screenshots show the desktop app with simulated readings.*

## Your first comparison

1. Extract the Windows ZIP and run **Setup.exe**. Start a game in SteamVR and put on your headset.
2. Open **Game test** and choose **Start • 2 minutes**. Enter the actual SteamVR scale and video connection if you plan to compare. Play as usual.
3. Read the result and change one setting yourself. Start a new test with the updated values. Play a similar stretch of the game.
4. Open **History** and Ctrl-click two runs. A busier scene or a different refresh rate can also explain a difference.

| [See what to try next](assets/result.png) | [Compare two runs](assets/history.png) |
| :--- | :--- |
| [![See what to try next](assets/result.png)](assets/result.png) | [![Compare two runs](assets/history.png)](assets/history.png) |

At 90 Hz, the headset refreshes every **11.1 ms**. Check the GPU graph alongside the FPS graph. **Compositor FPS** measures SteamVR’s compositor. A game may render fewer frames.

- **Overview → HUD settings** puts the display in your headset. Switch it off if it flickers or causes discomfort.
- **Ask about test** explains the result. Built-in explanations work without a model. Local Ollama is optional. Treat suggestions as experiments.
- **Ctrl+K** finds tools. ADB is optional and supplies extra sensor readings on supported headsets.

<details>
<summary>Live graphs and headset status</summary>

![Live graphs and headset status](assets/overview.png)

</details>

## Privacy

Benchmarks work locally. Sharing is optional. Automatic submission is off by default. The pilot links submissions by installation key. The first eligible test counts, and up to three recent runs refine one contribution. A group needs 30 qualifying installations. The pilot currently supports 50 keys.

GitHub issues are public. Tell us what you expected, what happened and which headset you used. Leave out personal details, raw reports, keys and desktop screenshots.

[Privacy](PRIVACY.md#english) · [Third-party software](THIRD_PARTY.md) · [Report a bug or suggest an idea](https://github.com/kam79112-create/VR-LAB/issues/new/choose)

---

This repository hosts Windows releases and feedback. The application source is private.

© 2026 **Трикстер** · [VRLabTools](https://github.com/kam79112-create)
