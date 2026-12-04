# PlotMathika – Downloads

PlotMathika verbindet 2D- und 3D-Plots, Kurvendiskussion, Mathematiktrainer, PM-Calc, Arbeitsblätter und die Zeichenwerkstatt **Zirkel und Lineal**.

Aktuell stehen das Windows-Installationsprogramm **0.28.47** und das Ubuntu-Paket **0.28.46** bereit; die Programmübersicht beschreibt Version 0.28.28. Der neue Windows-Installer bietet die Wahl zwischen einer Installation für das aktuelle Konto und für alle Benutzer.

[Cover herunterladen](cover/PlotMathika-Cover-02-hell.png)

## Aktuelle Installationspakete

- [Ubuntu amd64 – DEB-Paket 0.28.46](plotmathika_0.28.46-1_amd64.deb?raw=true)
- [Windows x64 – Installationsprogramm 0.28.47](PlotMathika-0.28.47-Win64-Setup.exe?raw=true)
- [Windows x64 – vorherige Version 0.28.46](PlotMathika-0.28.46-Win64-Setup.exe?raw=true)
- [Prüfsummen](SHA256SUMS)

**Windows:** Version 0.28.45 kann beim Start einen Bitmap-Fehler anzeigen. Bitte eine korrigierte Version ab 0.28.46 verwenden.

## macOS: experimentelle Testversion für Apple Silicon

- [PlotMathika 0.28.47 – macOS-Testversion herunterladen](PlotMathika-0.28.47-macOS-AppleSilicon-Test.dmg?raw=true)

Diese erste Testversion ist für Macs mit Apple-Chip (M1 und neuer) gebaut. Sie wurde mit Lazarus für ARM64 kompiliert und das App-Paket auf dem Build-Rechner geprüft; die Anwendung wurde noch nicht auf macOS 26 oder 27 und nicht interaktiv getestet. **PDF-Export und lokale KI sind für macOS noch nicht eingerichtet.**

Installation: Das Disk-Image öffnen und PlotMathika in den Programme-Ordner ziehen. Die Testversion ist nicht mit einer Apple Developer ID signiert oder von Apple notarisiert. macOS kann daher das erste Öffnen blockieren. Falls die Datei aus dieser vertrauenswürdigen Quelle stammt: einmal öffnen und dann in Systemeinstellungen → Datenschutz & Sicherheit gegebenenfalls „Dennoch öffnen“ wählen. [Apple-Anleitung](https://support.apple.com/de-de/102445).

## Vorherige Installationspakete: Version 0.28.45

- [Ubuntu amd64 – DEB-Paket](plotmathika_0.28.45-1_amd64.deb?raw=true)
- [Windows x64 – Installationsprogramm](PlotMathika-0.28.45-Win64-Setup.exe?raw=true)
- [Prüfsummen](SHA256SUMS)

Die Pakete enthalten Projekte, Arbeitsblätter und Zeichenblätter samt Beispielen. Unter Windows liegen sie in den gleichnamigen Installationsordnern. Unter Ubuntu werden sie bei Bedarf in `~/Dokumente/PlotMathika/` kopiert. Projektdateidialoge starten im Unterordner `dokumente`.

## Vorherige Installationspakete: Version 0.28.30

- [Ubuntu amd64 – DEB-Paket](plotmathika_0.28.30-1_amd64.deb?raw=true)
- [Windows x64 – Installationsprogramm](PlotMathika-0.28.30-Win64-Setup.exe?raw=true)
- [Prüfsummen](SHA256SUMS)

Modell und Ordner können ohne Anmeldung im Trainer gewählt werden. Die KI-Laufzeit ist enthalten; die Modelle werden einzeln von der Originalquelle geladen:

- [Qwen3 1.7B Q8 (ca. 1,8 GB)](https://huggingface.co/Qwen/Qwen3-1.7B-GGUF/resolve/main/Qwen3-1.7B-Q8_0.gguf)
- [Qwen3 4B Q4 (ca. 2,5 GB)](https://huggingface.co/Qwen/Qwen3-4B-GGUF/resolve/main/Qwen3-4B-Q4_K_M.gguf)

Unter Windows lädt der Startmenüeintrag **KI einrichten** eines oder beide Modelle in den Ordner `SLM` und prüft die SHA-256-Werte. Unter Ubuntu kann die heruntergeladene GGUF-Datei im Trainer über **Modell wählen** ausgewählt werden. Im Ubuntu-Systempaket ist der Standardordner `/usr/lib/plotmathika/SLM`; die Modelldatei darf auch im persönlichen Ordner liegen.

Der Windows-Installer 0.28.47 wurde einschließlich beider Installationsarten unter Wine geprüft; ein Test auf einem echten Windows-Mehrbenutzersystem steht noch aus. Der Zeitstrahl ist ohne Porträts enthalten.

## Vorherige Installationspakete: Version 0.28.29

- [Ubuntu amd64 – DEB-Paket](plotmathika_0.28.29-1_amd64.deb?raw=true)
- [Windows x64 – Installationsprogramm](PlotMathika-0.28.29-Win64-Setup.exe?raw=true)

## Vorherige Installationspakete: Version 0.28.28

- [Ubuntu amd64 – DEB-Paket](plotmathika_0.28.28-1_amd64.deb?raw=true)
- [Windows x64 – Installationsprogramm](PlotMathika-0.28.28-Win64-Setup.exe?raw=true)

## Ältere Installationspakete: Version 0.28.17

- [Ubuntu amd64 – DEB-Paket](plotmathika_0.28.17-1_amd64.deb?raw=true)
- [Windows x64 – Installationsprogramm](PlotMathika-0.28.17-Win64-Setup.exe?raw=true)
- [Programmbroschüre mit Screenshots](PlotMathika-Programmuebersicht.pdf)
- [Versionshistorie](Versionshistorie.md)
- [SHA-256-Prüfsummen](SHA256SUMS)

Unter Windows das Installationsprogramm ausführen und zwischen der Installation für das aktuelle Konto und für alle Benutzer wählen. Für die Installation für alle Benutzer sind Administratorrechte erforderlich. Persönliche Dateien und KI-Modelle werden bei dieser Installationsart im jeweiligen Benutzerprofil abgelegt.

Unter Ubuntu im Downloadordner ausführen.

```bash
sudo apt install ./plotmathika_0.28.46-1_amd64.deb
```

Die Pakete enthalten Beispiele, Lernmaterial und die Zeicheninstrumente. Der optionale KI-Dialog benötigt ein separat eingerichtetes lokales Modell. Bei Version 0.28.28 benötigt der Zeitstrahl unter Ubuntu die [separate Inhaltsdatei ohne Porträts](zusatzdateien/mathematikgeschichte.json?raw=true).

## Zirkel und Lineal

[Werkzeuge und freigestellte Notiz](screenshots/zirkel-und-lineal-werkzeuge.png) · [Koordinatensystem auf Millimeterpapier](screenshots/zirkel-und-lineal-millimeterpapier.png) · [Koordinatensystem auf Karopapier](screenshots/zirkel-und-lineal-karo.png)
