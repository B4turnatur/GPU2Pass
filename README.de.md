<div align="center">

<img src="images/banner-de.png" alt="GPU2Pass: Große Videos. Kleine Dateien. Daneben das Programmfenster mit Warteschlange, Vorschau und Zeitleiste." width="100%">

<br><br>

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-1c1c1c?style=flat-square)
![NVIDIA](https://img.shields.io/badge/NVIDIA-NVENC-a8e85a?style=flat-square)
![Formate](https://img.shields.io/badge/AV1-HEVC%20%7C%20H.264-1c1c1c?style=flat-square)
[![Version](https://img.shields.io/github/v/release/B4turnatur/GPU2Pass?style=flat-square&label=Version&color=a8e85a)](https://github.com/B4turnatur/GPU2Pass/releases/latest)

<a href="https://github.com/B4turnatur/GPU2Pass/releases/latest/download/GPU2Pass-Setup.exe"><img src="https://img.shields.io/badge/Download%20f%C3%BCr%20Windows-a8e85a?style=for-the-badge" alt="Download für Windows" height="38"></a>

**[www.gpu2pass.com](https://www.gpu2pass.com/de/)**

[English](README.md) · **Deutsch**

[Loslegen](#loslegen) · [Formate](#fast-jedes-video-geht) · [Tempo](#viel-schneller-als-die-cpu) · [Funktionen](#funktionen) · [Anleitung (Englisch)](docs/guide.md) · [Fragen](#fragen)

</div>

GPU2Pass macht große Videos auf deiner NVIDIA-Grafikkarte klein, **ohne sichtbaren Verlust**. Es braucht nur einen Bruchteil der Zeit von 2-Pass auf der CPU, und zu jedem Ergebnis siehst du die gemessene Qualität. Fast jede Videodatei geht, vom Handyclip bis zu alten AVI-Dateien und DVDs.

<img src="images/shrink.webp" alt="Vier Videos laufen nacheinander durch, Fortschritt und gesparte Größe wachsen. Am Ende sind aus 378,6 MB 51,5 MB geworden." width="100%">

<sub>Vier Clips in 1440p, 379 MB rein, 51 MB raus. Echte Aufnahme des Programms in normalem Tempo.</sub>

## Loslegen

1. **[GPU2Pass-Setup.exe](https://github.com/B4turnatur/GPU2Pass/releases/latest/download/GPU2Pass-Setup.exe)** herunterladen und starten. Es enthält alles und braucht keine Adminrechte.
2. Videos ins Fenster ziehen.
3. **Start** drücken. Die kleine Datei liegt danach neben dem Original, das unverändert bleibt.

GPU2Pass ist kostenlos und läuft unter Windows 10 und 11 (64 Bit) mit NVIDIA-Treiber 610 oder neuer.

| Grafikkarte | AV1 | HEVC | H.264 | Hinweis |
|---|:-:|:-:|:-:|---|
| GeForce RTX 50 | ✅ | ✅ | ✅ | RTX 5050 bis 5090 |
| GeForce RTX 40 | ✅ | ✅ | ✅ | RTX 4050 bis 4090 |
| GeForce RTX 30, RTX 20, GTX 16 | – | ✅ | ✅ | GTX 1650 bis RTX 3090 Ti |
| GeForce GTX 10 und älter | – | – | – | kein Treiber 610 verfügbar |

Wie läuft es auf deiner Karte? Ein kurzer [Bericht](../../issues/new?template=graphics-card.yml) hilft sehr, auch wenn alles klappt.

> [!NOTE]
> Das Setup ist noch nicht signiert, deshalb warnt Windows möglicherweise. Die Prüfsumme steht auf der [Release-Seite](https://github.com/B4turnatur/GPU2Pass/releases/latest), und [so vergleichst du sie](docs/troubleshooting.md#installing) (Englisch).

## Fast jedes Video geht

<img src="images/formats-de.png" alt="MP4, MKV, MOV, AVI, DivX, Xvid, WMV, VOB, MPG, TS, DV, MTS, ProRes, GIF und viele mehr gehen hinein, AV1, HEVC oder H.264 kommt heraus. 105 von 105 Testdateien gingen, bis 8K, mit gemessener VMAF von 93 bis 95." width="100%">

Alte AVI-Dateien, DVDs, Aufnahmen vom Camcorder oder riesige ProRes-Dateien aus dem Schnitt: Zieh sie einfach hinein wie jedes andere Video. Heraus kommen kleine Dateien in der Qualität, die du gewählt hast.

- **Alte Aufnahmen sehen auf heutigen Bildschirmen besser aus.** Die Streifen von DVD, DV und Fernsehen sind weg, Bewegungen laufen flüssig.
- **Ganze Ordner auf einmal**, auch mit bunt gemischten Formaten.
- **Falsche oder fehlende Endung?** Zieh die Datei einzeln hinein, GPU2Pass erkennt sie trotzdem.

| 10 Sekunden Video | Vorher | Nachher (AV1) | VMAF |
|---|--:|--:|--:|
| AVI mit Xvid | 16,5 MB | **3,1 MB** | 93,5 |
| WMV | 19,4 MB | **3,1 MB** | 93,7 |
| DVD (VOB) | 31,2 MB | **6,4 MB** | 93,9 |
| Camcorder (DV) | 36,0 MB | **6,2 MB** | 92,9 |
| MOV mit MJPEG | 49,1 MB | **5,0 MB** | 94,2 |
| ProRes 422 | 143,0 MB | **4,7 MB** | 93,7 |

<sub>Spielaufnahmen, die wir in jedem Format in hoher Qualität gespeichert haben, Ziel 93. Wie viel du sparst, hängt von deinen Dateien ab. VMAF schätzt, wie gut ein Bild aussieht, höchstens 100. Durchsichtigkeit geht verloren.</sub>

## Viel schneller als die CPU

<img src="images/speed-de.webp" alt="Rennen zwischen 2-Pass auf der CPU und GPU2Pass für 60 Sekunden Video in 1440p60. HEVC 149,9 gegen 5,3 Sekunden, AV1 114,6 gegen 6,3, H.264 33,1 gegen 6,1." width="100%">

Vergleichbare Qualität wie 2-Pass auf der CPU in einem Bruchteil der Zeit, und die schwachen Stellen sind besser geschützt:

| 60 s in 1440p60 | Zeit | Größe | VMAF im Schnitt | Schwächste Sekunde | Sekunden unter 90 |
|---|--:|--:|--:|--:|--:|
| **GPU2Pass, HEVC** | **5,3 s** | 112,8 MB | **94,0** | **90,7** | **0** |
| x265 medium, 2-Pass | 149,9 s | **110,4 MB** | 93,7 | 86,2 | 7 |
| **GPU2Pass, AV1** | **6,3 s** | **84,7 MB** | 93,4 | **91,0** | **0** |
| SVT-AV1 Preset 6, 2-Pass | 114,6 s | 91,4 MB | **94,4** | 86,8 | 7 |
| **GPU2Pass, H.264** | **6,1 s** | **138,5 MB** | 94,0 | **90,4** | **0** |
| x264 medium, 2-Pass | 33,1 s | 143,0 MB | **94,6** | 89,3 | 2 |

<sub>Ein einzelner Clip, RTX 5070 Ti gegen Ryzen 9 9950X. [Wie gemessen wurde](docs/benchmarks.md#gpu2pass-and-2-pass-encoding-on-the-cpu) (Englisch)</sub>

Auf einer RTX 5070 Ti schafft GPU2Pass 12- bis 16-fache Echtzeit bei 1080p60 und 1440p60 und 6- bis 8-fache bei 4K60 ([alle Werte](docs/benchmarks.md#speed-by-resolution), Englisch).

[VMAF](https://github.com/Netflix/vmaf) ist ein Messverfahren von Netflix. Es schätzt, wie gut ein Mensch das Bild findet, auf einer Skala bis 100.

## Sieh den Unterschied, oder auch nicht

<img src="images/compare.webp" alt="Ein Schieber fährt über das vergrößerte Bild. Links das Original mit 98,2 MB, rechts das Ergebnis mit 17,1 MB. Ein Unterschied ist nicht zu sehen." width="100%">

Der eingebaute Vergleich zeigt Original und Ergebnis Bild für Bild. Links 98,2 MB, rechts 17,1 MB. Traust du deinen Augen nicht, schalte auf die Differenz um: Was schwarz ist, ist gleich.

## Warum nicht einfach normal encodieren?

Alle drei Verfahren liefen auf derselben Grafikkarte mit demselben AV1-Encoder.

<img src="images/comparison-de.png" alt="Bei gleicher Dateigröße liegen mit fester Bitrate 41 Sekunden unter VMAF 90, mit fester Qualitätsstufe 13, mit GPU2Pass keine. Ohne schwache Sekunde braucht feste Bitrate 377 MB, GPU2Pass 213 MB, das Original hatte 1.204 MB." width="100%">

| Verfahren | Größe | Zeit | VMAF im Schnitt | Schwächste Sekunde | Sekunden unter 90 |
|---|--:|--:|--:|--:|--:|
| **GPU2Pass Turbo, Ziel 93** | **213 MB** | **13,9 s** | 93,6 | **91,0** | **0** |
| Feste Qualitätsstufe (CQ 38,5) | 224 MB | 51,7 s | 94,3 | 87,1 | 13 |
| Feste Bitrate (VBR) | 218 MB | 51,5 s | 92,9 | 80,8 | 41 |
| Feste Bitrate, 1,75-mal so hoch | 377 MB | 51,4 s | **96,8** | 90,5 | **0** |

Im Durchschnitt liegt die feste Qualitätsstufe sogar leicht vorn. Sie lässt aber 13 Sekunden übrig, die sichtbar schwächer sind, GPU2Pass keine.

Ist dein Video schon stark komprimiert, lässt sich wenig sparen. GPU2Pass behält auf Wunsch nur Ergebnisse, die kleiner sind als das Original.

<sub>Ein einzelner Clip mit 162 Sekunden. Bei sehr gleichförmigen Aufnahmen ist der Abstand kleiner. [Wie gemessen wurde](docs/benchmarks.md#gpu2pass-fixed-quality-and-fixed-bitrate) (Englisch)</sub>

### Und andere Programme?

| | GPU2Pass | [HandBrake](https://handbrake.fr) | [ab-av1](https://github.com/alexheretic/ab-av1) | [Av1an](https://github.com/rust-av/Av1an) | [sptenc](https://github.com/hekmon/sptenc) |
|---|:-:|:-:|:-:|:-:|:-:|
| Du gibst ein Qualitätsziel vor, das nachgemessen wird | ✅ | – | ✅ | ✅ | ✅ |
| Encodieren auf der Grafikkarte | ✅ | ✅ | ✅ | – | ✅ |
| Fenster statt Kommandozeile | ✅ | ✅ | – | Terminal | – |
| Videoeditor mit mehreren Spuren | ✅ | – | – | – | – |
| Läuft auch ohne NVIDIA-Karte | – | ✅ | ✅ | ✅ | ✅ |
| Quelloffen | – | ✅ | ✅ | ✅ | ✅ |

<sub>Stand Dezember 2026. „–“ heißt: in der Anleitung des Programms nicht beschrieben. Stimmt etwas nicht mehr? Schreib gern ein Issue.</sub>

### Wer hat unter 10 MB das beste Bild?

Bei Discord und vielen anderen ist bei 10 MB Schluss. Jedes Programm bekam dieselben vier freien Filme und musste jeden unter diese Grenze bringen. In H.264 und HEVC hatte GPU2Pass im Schnitt das beste Bild. Mit AV1 ist Video Shrink auf dem Prozessor fast gleichauf. Schneller waren nur Programme, die beim Bild mehr abgeben.

| Vier Filme unter 10 MB | Zeit | VMAF im Schnitt | Schwächste Sekunde | Geschafft |
|---|--:|--:|--:|--:|
| **GPU2Pass, AV1** | 38,4 s | **92,6** | **81,2** | 4 von 4 |
| Video Shrink, CPU, AV1 | 45,2 s | 92,3 | 77,8 | 4 von 4 |
| **GPU2Pass, HEVC** | 31,1 s | 91,2 | 78,5 | 4 von 4 |
| **GPU2Pass, H.264** | 30,6 s | 89,4 | 74,9 | 4 von 4 |
| Video Shrink, GPU H.265 | 40,1 s | 88,2 | 58,8 | 4 von 4 |
| Video Shrink, GPU, H.264 | 21,0 s | 87,7 | 60,1 | 4 von 4 |
| CompressO, GPU, H.264 | 34,1 s | 87,2 | 65,7 | 4 von 4 |
| HandBrake, Vorgabe Social, H.264 | 29,2 s | 85,6 | 64,3 | 4 von 4 |
| HandBrake, von Hand, H.264 | 49,0 s | 82,7 | 48,2 | 4 von 4 |
| FFmpeg, 2-Pass, H.264 | 29,7 s | 82,5 | 49,0 | 4 von 4 |
| FFmpeg, GPU, H.264 | 15,6 s | 81,9 | 43,1 | 3 von 4 |
| CompressO, CPU, H.264 | 57,7 s | 81,5 | 50,0 | 4 von 4 |

<sub>Zeit für alle vier Filme zusammen, RTX 5070 Ti und Ryzen 9 9950X. [Wie gemessen wurde](docs/benchmarks.md#against-other-programs-below-10-mb), mit weiteren Vergleichen (Englisch)</sub>

## Funktionen

<img src="images/start.webp" alt="Startseite mit Smart 2-Pass, Wunschgröße und Editor als große Karten, darunter weitere Aufgaben und zuletzt benutzte Videos" width="100%">

### Bildschirm aufnehmen

<img src="images/record.webp" alt="Laufende Aufnahme mit Pegeln für PC-Ton und Mikrofon, Replay-Puffer und letzten Aufnahmen" width="100%">

Nimm den Bildschirm, ein Fenster oder einen Ausschnitt auf, mit PC-Ton und Mikrofon auf getrennten Spuren. Der Replay-Puffer behält die letzten 15 Sekunden bis 10 Minuten. So kannst du einen Moment auch noch sichern, wenn er schon vorbei ist. Ohne dein Zutun wird nichts aufgenommen.

### Auf die Wunschgröße bringen

<img src="images/target-size.webp" alt="Wunschgröße: Vier Videos links sollen je 10 MB groß werden. Original und Ergebnis teilen sich das Bild, rechts steht die Note 94." width="100%">

Sag, wie groß die Datei höchstens werden darf, zum Beispiel 10 MB, und sieh Original und Ergebnis nebeneinander, bevor du startest. Format, Auflösung, Bildrate, Bild und Ton gehen von selbst, oder du stellst sie selbst ein. Das geht mit einem Clip oder mit einem ganzen Ordner auf einmal.

### Ordner, die sich selbst aufräumen

<img src="images/watch.webp" alt="Ein überwachter Ordner mit 17 Videos als Bildern, vier sind fertig und bis zu 89 Prozent kleiner. Links steht bei jedem Unterordner, was fertig und was noch offen ist" width="100%">

Wähle den Ordner, in dem deine Aufnahmen landen. Neue Videos darin werden von selbst kleiner, mit eigenen Einstellungen für jeden Ordner. Du siehst alle Videos als Bilder, was fertig ist und was noch offen ist, und ersetzt alle fertigen Originale mit einem Knopf.

### Clip teilen in zwei Klicks

Rechtsklick auf ein Video, **Teilen …**, dann <kbd>Strg</kbd> + <kbd>V</kbd> in Discord oder WhatsApp. GPU2Pass bringt den Clip unter die Größengrenze und sagt vorher, wie er aussehen wird. Im Spiel erledigt das eine einzige Taste mit deinem letzten Replay. Hochgeladen wird nichts.

### Die besten Momente finden

<img src="images/highlights.webp" alt="Lange Aufnahme mit zwei lauten Stellen, die in der Zeitleiste markiert sind" width="100%">

Highlights spielt deine Aufnahme sofort ab, geht lange durch und markiert laute und bewegte Stellen. Du behältst oder verwirfst sie und speicherst sie als Clips, gibst sie in die Warteschlange oder baust einen Film im Takt deiner Musik. Oder du lässt das Suchen weg und wählst die Stellen selbst aus. Das alles läuft auf deinem Rechner, ohne Hochladen.

Wenn du magst, beschreibt ein kleines KI-Modell auf deinem eigenen PC deine Clips und stellt die besten nach oben. Es ist freiwillig und steckt nicht im Setup: Ein Klick lädt es (3,4 GB), ein Klick entfernt es wieder. Es kann sich irren, deshalb markiert es Vermutungen.

### Eine KI, die deine Clips kennt

Frag sie, welcher Clip der witzigste war, lass dir Titel vorschlagen oder häng einen Clip an und frag, was darin passiert. Du kannst ihr beim Nachdenken zusehen. Sie gibt deinen Clips auch richtige Namen, mit dem besten Satz, der gefallen ist, und den Freunden, die dabei waren. Du siehst jeden Namen, bevor sich etwas ändert.

Wie sie schreibt, bestimmst du: eigene Vorschriften, ein anderer Stil für jedes Spiel, ein größeres Modell, wenn deine Grafikkarte Platz dafür hat. Das alles bleibt auf deinem PC.

### Untertitel von selbst

GPU2Pass schreibt mit, was in deinem Clip gesagt wird, und legt fertige Untertitel darauf, auf Wunsch Wort für Wort, leuchtend oder bewegt und mit einer Farbe für jede Stimme. Reden zwei gleichzeitig, stehen beide da. Einen falsch verstandenen Namen verbesserst du einmal, dann stimmt er überall, oder du schreibst direkt im Bild. Oder du schneidest am Text: Satz markieren, <kbd>Entf</kbd> drücken, und er ist aus dem Film.

Die Spracherkennung ist freiwillig, läuft nur auf deinem PC und geht auch ohne Grafikkarte. Ein Klick lädt sie (543 MB), ein Klick entfernt sie wieder. Bei lautem Spielton oder wenn mehrere gleichzeitig reden, verhört sie sich öfter.

### Alle Videos an einem Ort

<img src="images/library.webp" alt="Mediathek mit zwölf Videos als große Vorschaubilder, links Ordner und Hilfen zum Aufräumen" width="100%">

Die Mediathek zeigt deine Ordner mit Vorschau, Suche, Sternen und Sammlungen. Tipp ein, was passiert ist oder gesagt wurde, und ein Klick spielt den Clip genau ab dort. Auch wenn du irgendwo in GPU2Pass eine Datei öffnest, wählst du sie direkt hier aus. Sie findet die größten Dateien und doppelte Videos. Umbenennen und Einsortieren geht mit Vorschau und Rückgängig. Dazu zeigt sie Clips von diesem Tag vor einem Monat oder Jahr, spielt auf Wunsch einen zufälligen und blickt auf deinen Monat oder dein Jahr zurück.

### Videoeditor

<img src="images/editor.webp" alt="Der Videoeditor spielt vier Clips mit Titeln ab, darunter die Zeitleiste mit Bild- und Tonspuren." width="100%">

Mehrere Bild- und Tonspuren, Titel, Übergänge, Schlüsselbilder, Masken, Verfolgen, Tempokurven und Mehrkamera. Farbkorrektur und Freistellen gehören dazu. Einen Moment betonst du in zwei Klicks mit Zoom, Zeitlupe oder Standbild und passendem Ton. Mit einem Klick passend für YouTube, Discord oder WhatsApp ausgeben.

### Erst die richtige Qualität finden

<img src="images/test-bench.webp" alt="Prüfstand: dasselbe Video in AV1 und HEVC in je drei Qualitätsstufen, mit geschätzter Größe, Ersparnis und gemessenem VMAF" width="100%">

Der Prüfstand verkleinert ein kurzes Stück deines Videos in mehreren Stufen. Du siehst die geschätzte Größe und die gemessene Qualität, vergleichst das Bild und übernimmst die passende Stufe mit einem Klick. Ein Blindtest zeigt dir, ob du den Unterschied wirklich siehst.

### Werkzeuge für den Alltag

<img src="images/tools.webp" alt="Bereich Werkzeuge mit 29 Helfern, vom Reparieren eines Videos bis zum Umrechnen von 360-Grad-Aufnahmen" width="100%">

<sub>Die Bilder zeigen die englische Oberfläche, das Programm gibt es auch auf Deutsch.</sub>

### Und alles, was man drumherum braucht

<table>
<tr>
<td width="50%"><img src="images/color.webp" alt="Farbregler neben einer Nachtlandschaft mit Kino-Look" width="100%"></td>
<td width="50%"><img src="images/crop.webp" alt="Hochkant-Ausschnitt über einem Landschaftsvideo" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>Farbe, Looks und eigene LUTs mit Live-Vorschau</sub></td>
<td align="center"><sub>Zuschneiden, drehen, 9:16 für Shorts</sub></td>
</tr>
<tr>
<td width="50%"><img src="images/audio.webp" alt="Tonwerkstatt mit großer Wellenform" width="100%"></td>
<td width="50%"><img src="images/converter.webp" alt="Formatwandler zeigt je Datei, was unverändert bleibt" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>Ton schneiden, Lautheit angleichen, Rauschen mindern</sub></td>
<td align="center"><sub>Formate umwandeln, verlustfrei wo es geht</sub></td>
</tr>
<tr>
<td width="50%"><img src="images/system-load.webp" alt="Live-Kurven für Grafikkarte, Encoder, Decoder und Prozessor beim Encodieren" width="100%"></td>
<td width="50%"><img src="images/export.webp" alt="Ausgabe-Dialog mit Vorlagen für YouTube, Discord und WhatsApp" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>Live sehen, was gerade bremst</sub></td>
<td align="center"><sub>Vorlagen für jeden Zweck</sub></td>
</tr>
<tr>
<td width="50%"><img src="images/difference.webp" alt="Fast schwarzes Differenzbild" width="100%"></td>
<td width="50%"><img src="images/history.webp" alt="Verlauf mit vier fertigen Dateien und 327,1 MB Ersparnis" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>Differenz: Schwarz heißt gleich</sub></td>
<td align="center"><sub>Verlauf mit allem, was du gespart hast</sub></td>
</tr>
<tr>
<td width="50%"><img src="images/search.webp" alt="Suchfeld mit Aktionen und Einstellungen zum Wort audio" width="100%"></td>
<td width="50%"><img src="images/light-de.webp" alt="Dasselbe Fenster in der hellen Darstellung" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>Jede Funktion finden mit Strg + K</sub></td>
<td align="center"><sub>Hell, dunkel oder schwarz, in deiner Farbe</sub></td>
</tr>
<tr>
<td width="50%"><img src="images/settings.webp" alt="Einstellungen mit acht Seiten, hier Farben, Größe und Abstände" width="100%"></td>
<td width="50%"><img src="images/updates.webp" alt="Seite Updates mit installierter Version und automatischen Updates" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>Alle Einstellungen an einem Ort, mit Suche</sub></td>
<td align="center"><sub>Aktualisiert sich beim Beenden selbst</sub></td>
</tr>
</table>

<details>
<summary><b>Alle Funktionen</b></summary>

<br>

**Aufnehmen**
- Bildschirm, Fenster oder Ausschnitt in AV1, HEVC oder H.264, 15 bis 240 Bilder je Sekunde
- PC-Ton und Mikrofon als getrennte Spuren oder nur der Ton eines Programms
- Replay-Puffer, Marker, Zeitplan, automatisch teilen, Kamerabild
- Eine Taste, die das Replay sichert und fertig zum Teilen macht

**Mediathek und Highlights**
- Vorschau, Suche, Sterne, Sammlungen, Notizen
- Clips von diesem Tag aus früheren Monaten und Jahren, zufälliger Clip, alles nacheinander abspielen, Rückblick auf Monat und Jahr
- Große und doppelte Dateien finden, umbenennen (<kbd>F2</kbd>) und einsortieren mit Rückgängig
- Laute und bewegte Stellen, eigene Geräusche oder Anzeigen finden, Ladebildschirme herausschneiden
- Oder die Aufnahme ansehen und Stellen von Hand wählen, mit Vorschau vor dem Speichern
- Auf Wunsch eine KI auf deinem PC, die Clips Schritt für Schritt beschreibt, sortiert und neue ansieht, während du weg bist
- Clips von der KI benennen lassen, mit Vorschau und Rückgängig, in deinem Stil und je Spiel anders
- Mit der KI über deine Clips reden und nachlesen, wie sie auf einen Titel kam
- Suche nach Inhalt: was zu sehen war und was gesagt wurde
- Videos, Musik und Bilder überall aus der Mediathek wählen, mit Vorschau und Filtern

**Verkleinern**
- Nimmt fast jedes Video: MKV, MP4, MOV, AVI, WMV, DVD, DV, MPG, TS, FLV, WebM, ProRes, GIF und viele mehr, bis 8K
- Alte Aufnahmen von Kamera, DVD und Fernseher ohne Streifen
- Ziel als Qualität, Prozent oder Bitrate
- Wunschgröße: ein Video oder eine ganze Liste unter eine Grenze in MB bringen, mit Vergleich vor dem Start
- Clip für Discord oder WhatsApp teilen, direkt in die Zwischenablage, auch aus dem Windows-Explorer
- Warteschlange mit Ordnern und Unterordnern, Dateien und ganze Ordner darin verschieben und umbenennen, alles mit Rückgängig
- Zusammenfassung am Ende, Meilensteine für den gesparten Platz
- Überwachte Ordner mit eigenen Einstellungen, ihren Videos als Bilder und Protokoll. Verpasste Aufnahmen werden nachgeholt
- Je Unterordner sehen, was fertig und was noch offen ist, einzelne ausschließen
- Nach einem Neustart gleich bereit, auch mit vielen Videos auf einem Netzlaufwerk
- Jederzeit Pause
- Erkennt Videos, die es schon verkleinert hat, auch nach dem Umbenennen. Du kannst Videos auch selbst als erledigt markieren
- Drei Fragen, ein passender Vorschlag
- Mehrere Fassungen einer Datei in einem Durchgang
- Nur nachts arbeiten, Pause bei Spiel, Akku oder heißer Karte
- Macht nach Absturz oder Stromausfall weiter
- Kommandozeile und Batch-Dateien
- Qualitätsreihe, Blindtest und Test der Grafikkarte
- Regeln für neue Dateien, Namen nach Muster, doppelte Videos finden
- Start zu einer Uhrzeit, PC danach schlafen legen
- Vergleich von Original und Ergebnis mit Schieber, nebeneinander oder als Differenz, auch als Bild speicherbar
- Bitratenverlauf, der beim Abspielen mitläuft
- 10 Bit und HDR
- Schätzung je Video, ob sich das Verkleinern lohnt
- Original erst ersetzen, wenn genug gespart wurde und die Qualität stimmt
- Viele Originale mit einem Knopf ersetzen, nach einem Blick auf jedes Paar

**Bild**
- Zuschneiden von Hand oder per Zahl, drehen, spiegeln, schwarze Ränder erkennen
- Farbregler, Looks, eigene LUTs, Vignette, Filmkorn
- Bereiche verpixeln, Wasserzeichen, Text, Stabilisieren
- Alte Videos aufbereiten, Farbkurven, Weißabgleich, Fischauge und Horizont begradigen
- Hochrechnen auf 2×, 1440p oder 4K mit klassischem Verfahren

**Schneiden und Umwandeln**
- Schneiden ohne neu zu encodieren
- Dateien zusammenfügen, GIF und WebP erstellen
- MP4, MKV, MOV, WebM, TS, AVI sowie MP3, M4A, Opus, FLAC und WAV
- Format wechseln ohne Verlust, GIF mit Höchstgröße, 360-Grad-Video in ein normales Bild umrechnen
- Videos reparieren, Spuren und Untertitel bearbeiten, private Angaben entfernen, in Teile zerlegen

**Editor**
- Automatische Untertitel in 16 Stilen mit Leuchten und Bewegung, eine Farbe für jede Stimme, mehrere Sprachen in einem Video, mehrere Leute gleichzeitig, mit oder ohne KI, direkt im Bild schreiben, jedes Wort nach Gehör setzen, am Text schneiden, Ähs und Pausen entfernen
- Schnelle Ausgabe mit Turbo in der Qualität, die du wählst
- Aufschreiben, was in einem Video gesagt wird, als SRT, VTT oder Text
- Titelvorlagen, Zoomfahrten, Standbild, Tempo ändern
- Stille herausschneiden, an Szenen teilen, Kapitel für YouTube
- Musik leiser bei Sprache, Marker im Takt, Hochkant-Fassung
- Masken, Verpixeln mit Verfolgen, Tempokurven, Mehrkamera, Untertitel Wort für Wort
- Momente betonen, 20 Effekttöne, farbige Emojis, Zoom im Takt
- Frühere Stände des Projekts, auch nach einem Absturz

**Ton**
- Voreinstellungen, Equalizer, Zischlaute, Rauschsperre, Netzbrummen, Hall und Echo
- Lautheit für YouTube, Spotify, Podcast und Fernsehen
- Tonspuren einer Aufnahme mischen, Kommentar aufnehmen
- Lieder zu einem Mix verbinden, Stellen reparieren, Hörbücher mit Kapiteln, Text vorlesen lassen

**Bedienung**
- Suche über alle Aktionen und Einstellungen mit <kbd>Strg</kbd> + <kbd>K</kbd>, eingebaute Hilfe mit Suche
- Hell, dunkel, schwarz und hoher Kontrast, eigene Farbe, größere Schrift
- Kleines Fenster, eigene Tasten, Statistik
- Aktualisiert sich beim Beenden selbst, oder nur auf Knopfdruck
- Lässt sich von Claude, Codex und anderen KI-Programmen über den Chat bedienen, ab Werk aus
- Eigene Profile, Rückgängig, Verlauf auch als Tabelle für Excel
- Diagnosebericht ohne Namen und Pfade für Fehlermeldungen

Stabilisieren, Text im Bild, eingebrannte Untertitel und WebP brauchen zusätzlich ein vollständiges ffmpeg auf dem Rechner.

</details>

## Fragen

<details>
<summary><b>Werden meine Videos hochgeladen?</b></summary>
<br>
Nein. Encodieren und Messen laufen komplett auf deinem Rechner. Ins Netz geht das Programm selbst nur für zwei Dinge:

- **Updates.** Höchstens einmal am Tag fragt es GitHub nach der neuesten Version, lädt sie, wenn es eine gibt, und spielt sie beim Beenden ein. Abschalten kannst du das unter Einstellungen → Updates und Info.
- **Die freiwillige KI und die Spracherkennung.** Nur wenn du auf Installieren klickst, lädt GPU2Pass sie, größere Modelle und das Tempo-Paket von Hugging Face und GitHub. Danach gehen sie ohne Internet.

Schaltest du die KI-Steuerung ein und verbindest ein Programm wie Claude oder Codex, sieht dieses Programm Dateinamen und Angaben zu deinen Videos. Schaut es in ein Video hinein, gehen einzelne Bilder an seinen Anbieter. Die KI-Steuerung ist ab Werk aus.
</details>

<details>
<summary><b>Geht es mit AMD oder Intel?</b></summary>
<br>
Nein, das Verkleinern braucht den Encoder einer NVIDIA-Karte.
</details>

<details>
<summary><b>Welche Sprachen gibt es?</b></summary>
<br>
Deutsch und Englisch. Das Programm richtet sich nach Windows, umschalten kannst du unter Einstellungen → Allgemein.
</details>

<details>
<summary><b>Wo ist der Quellcode?</b></summary>
<br>
GPU2Pass ist zurzeit nicht quelloffen. Eine Veröffentlichung ist für später geplant, einen Termin gibt es noch nicht.
</details>

## Hilfe und Rückmeldung

- [Webseite](https://www.gpu2pass.com/de/): Blindtest machen, ein Video in 3D drehen und schätzen, was deine eigenen Videos wiegen würden
- [Anleitung](docs/guide.md): jeder Schritt vom ersten Video bis zu ganzen Ordnern (Englisch)
- [Problemlösung](docs/troubleshooting.md): Meldungen und was dagegen hilft (Englisch)
- [Änderungen](https://github.com/B4turnatur/GPU2Pass/releases): was neu ist, ab 7.3.0 auch auf Deutsch. [Alle Versionen](CHANGELOG.md) auf Englisch
- [Issue schreiben](../../issues/new/choose): Fehler, Ideen und Berichte zu deiner Grafikkarte, gern auf Deutsch

## Lizenz

© 2026 B4turnatur. Alle Rechte vorbehalten, Einzelheiten in der [LICENSE](LICENSE). Bilder und Texte dieser Seite dürfen nicht ohne Erlaubnis weiterverwendet werden. Der Quellcode der quelloffenen Teile, zum Beispiel FFmpeg, liegt als `GPU2Pass-Third-Party-Sources.zip` auf jeder [Release-Seite](https://github.com/B4turnatur/GPU2Pass/releases/latest).

NVIDIA, NVENC und GeForce sind Marken der NVIDIA Corporation. GPU2Pass ist ein unabhängiges Projekt.
