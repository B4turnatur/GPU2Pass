<div align="center">

<img src="images/banner.png" alt="GPU2Pass: Big videos. Small files. Next to it the app window with queue, preview and timeline." width="100%">

<br><br>

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-1c1c1c?style=flat-square)
![NVIDIA](https://img.shields.io/badge/NVIDIA-NVENC-a8e85a?style=flat-square)
![Formats](https://img.shields.io/badge/AV1-HEVC%20%7C%20H.264-1c1c1c?style=flat-square)
[![Version](https://img.shields.io/github/v/release/B4turnatur/GPU2Pass?style=flat-square&label=Version&color=a8e85a)](https://github.com/B4turnatur/GPU2Pass/releases/latest)

<a href="https://github.com/B4turnatur/GPU2Pass/releases/latest/download/GPU2Pass-Setup.exe"><img src="https://img.shields.io/badge/Download%20for%20Windows-a8e85a?style=for-the-badge" alt="Download for Windows" height="38"></a>

**[www.gpu2pass.com](https://www.gpu2pass.com)**

**English** · [Deutsch](README.de.md)

[Get started](#get-started) · [Formats](#almost-any-video-works) · [Speed](#much-faster-than-the-cpu) · [Features](#features) · [Guide](docs/guide.md) · [Questions](#questions)

</div>

GPU2Pass makes big videos small on your NVIDIA graphics card, **without visible loss**. It takes a fraction of the time that 2-pass encoding on the CPU needs, and you see the measured quality of every result. Almost any video file works, from phone clips to old AVI files and DVDs.

<img src="images/shrink.webp" alt="Four videos are encoded one after another. Progress and saved space grow; in the end 378.6 MB became 51.5 MB." width="100%">

<sub>Four 1440p clips, 379 MB in, 51 MB out. Real recording of the app at normal speed.</sub>

## Get started

1. Download and run **[GPU2Pass-Setup.exe](https://github.com/B4turnatur/GPU2Pass/releases/latest/download/GPU2Pass-Setup.exe)**. It contains everything and needs no admin rights.
2. Drag your videos into the window.
3. Press **Start**. The small file appears next to the original, which stays untouched.

GPU2Pass is free to use and runs on Windows 10 and 11 (64-bit) with NVIDIA driver 610 or newer.

| Graphics card | AV1 | HEVC | H.264 | Note |
|---|:-:|:-:|:-:|---|
| GeForce RTX 50 | ✅ | ✅ | ✅ | RTX 5050 to 5090 |
| GeForce RTX 40 | ✅ | ✅ | ✅ | RTX 4050 to 4090 |
| GeForce RTX 30, RTX 20, GTX 16 | – | ✅ | ✅ | GTX 1650 to RTX 3090 Ti |
| GeForce GTX 10 and older | – | – | – | no driver 610 available |

How does it run on your card? A short [report](../../issues/new?template=graphics-card.yml) helps a lot, also when everything works.

> [!NOTE]
> The installer is not signed yet, so Windows may show a warning. The [release page](https://github.com/B4turnatur/GPU2Pass/releases/latest) has the checksum, and [this is how you compare it](docs/troubleshooting.md#installing).

## Almost any video works

<img src="images/formats.png" alt="MP4, MKV, MOV, AVI, DivX, Xvid, WMV, VOB, MPG, TS, DV, MTS, ProRes, GIF and many more go in, AV1, HEVC or H.264 comes out. 105 of 105 test files worked, up to 8K, with a measured VMAF of 93 to 95." width="100%">

Old AVI files, DVDs, camcorder footage or huge ProRes files from editing: drag them in like any other video. They come out small, at the quality you chose.

- **Old recordings look better on today's screens.** The stripes of DVD, DV and TV footage are gone, and motion is smooth.
- **Whole folders at once**, with every format mixed together.
- **Wrong or missing file extension?** Drag the file in on its own and GPU2Pass recognizes it.

| 10 seconds of video | Before | After (AV1) | VMAF |
|---|--:|--:|--:|
| AVI with Xvid | 16.5 MB | **3.1 MB** | 93.5 |
| WMV | 19.4 MB | **3.1 MB** | 93.7 |
| DVD (VOB) | 31.2 MB | **6.4 MB** | 93.9 |
| Camcorder (DV) | 36.0 MB | **6.2 MB** | 92.9 |
| MOV with MJPEG | 49.1 MB | **5.0 MB** | 94.2 |
| ProRes 422 | 143.0 MB | **4.7 MB** | 93.7 |

<sub>Game footage that we saved in each format at high quality, target 93. How much you save depends on your files. VMAF estimates how good a picture looks, up to 100. Transparency is lost.</sub>

## Much faster than the CPU

<img src="images/speed.webp" alt="Race between 2-pass encoding on the CPU and GPU2Pass for 60 seconds of 1440p60 video. HEVC 149.9 against 5.3 seconds, AV1 114.6 against 6.3, H.264 33.1 against 6.1." width="100%">

Quality comparable to 2-pass encoding on the CPU in a fraction of the time, and the weak spots are better protected:

| 60 s of 1440p60 | Time | File size | Average VMAF | Weakest second | Seconds below 90 |
|---|--:|--:|--:|--:|--:|
| **GPU2Pass, HEVC** | **5.3 s** | 112.8 MB | **94.0** | **90.7** | **0** |
| x265 medium, 2-pass | 149.9 s | **110.4 MB** | 93.7 | 86.2 | 7 |
| **GPU2Pass, AV1** | **6.3 s** | **84.7 MB** | 93.4 | **91.0** | **0** |
| SVT-AV1 preset 6, 2-pass | 114.6 s | 91.4 MB | **94.4** | 86.8 | 7 |
| **GPU2Pass, H.264** | **6.1 s** | **138.5 MB** | 94.0 | **90.4** | **0** |
| x264 medium, 2-pass | 33.1 s | 143.0 MB | **94.6** | 89.3 | 2 |

<sub>One clip, RTX 5070 Ti against Ryzen 9 9950X. [How this was measured](docs/benchmarks.md#gpu2pass-and-2-pass-encoding-on-the-cpu)</sub>

On an RTX 5070 Ti, GPU2Pass reaches 12× to 16× real time at 1080p60 and 1440p60, and 6× to 8× at 4K60 ([all figures](docs/benchmarks.md#speed-by-resolution)).

[VMAF](https://github.com/Netflix/vmaf) is a measurement method by Netflix. It estimates how good a picture looks to people, on a scale up to 100.

## See the difference, or don't

<img src="images/compare.webp" alt="A slider moves across the enlarged picture. Left the original with 98.2 MB, right the result with 17.1 MB. No difference is visible." width="100%">

The built-in comparison shows original and result frame by frame. Left 98.2 MB, right 17.1 MB. If you don't trust your eyes, switch to the difference view: everything black is identical.

## Why not just encode normally?

All three methods ran on the same graphics card with the same AV1 encoder.

<img src="images/comparison.png" alt="At equal file size, fixed bitrate leaves 41 seconds below VMAF 90, fixed quality 13, GPU2Pass none. With no weak second, fixed bitrate needs 377 MB, GPU2Pass 213 MB; the original was 1,204 MB." width="100%">

| Method | Size | Time | Average VMAF | Weakest second | Seconds below 90 |
|---|--:|--:|--:|--:|--:|
| **GPU2Pass Turbo, target 93** | **213 MB** | **13.9 s** | 93.6 | **91.0** | **0** |
| Fixed quality level (CQ 38.5) | 224 MB | 51.7 s | 94.3 | 87.1 | 13 |
| Fixed bitrate (VBR) | 218 MB | 51.5 s | 92.9 | 80.8 | 41 |
| Fixed bitrate, 1.75× as high | 377 MB | 51.4 s | **96.8** | 90.5 | **0** |

On average, the fixed quality level is even slightly ahead. But it leaves 13 seconds that look noticeably weaker, GPU2Pass leaves none.

If your video is already heavily compressed, there is little to save. GPU2Pass can keep only results that are smaller than the original.

<sub>One clip with 162 seconds. With very uniform recordings the gap is smaller. [How this was measured](docs/benchmarks.md#gpu2pass-fixed-quality-and-fixed-bitrate)</sub>

### What about other tools?

| | GPU2Pass | [HandBrake](https://handbrake.fr) | [ab-av1](https://github.com/alexheretic/ab-av1) | [Av1an](https://github.com/rust-av/Av1an) | [sptenc](https://github.com/hekmon/sptenc) |
|---|:-:|:-:|:-:|:-:|:-:|
| You set a quality target that is actually measured | ✅ | – | ✅ | ✅ | ✅ |
| Encodes on the graphics card | ✅ | ✅ | ✅ | – | ✅ |
| Window instead of command line | ✅ | ✅ | – | Terminal | – |
| Multi-track video editor | ✅ | – | – | – | – |
| Works without an NVIDIA card | – | ✅ | ✅ | ✅ | ✅ |
| Open source | – | ✅ | ✅ | ✅ | ✅ |

<sub>As of December 2026. "–" means: not described in the tool's documentation. Something out of date? Please open an issue.</sub>

### Who gets the best picture below 10 MB?

Discord and many others stop at 10 MB. Every program got the same four free films and had to bring each one below that limit. In H.264 and HEVC, GPU2Pass kept the best picture on average. With AV1, Video Shrink on the CPU is almost level. Only programs that gave up more of it were faster.

| Four films below 10 MB | Time | Average VMAF | Weakest second | Made it |
|---|--:|--:|--:|--:|
| **GPU2Pass, AV1** | 38.4 s | **92.6** | **81.2** | 4 of 4 |
| Video Shrink, CPU, AV1 | 45.2 s | 92.3 | 77.8 | 4 of 4 |
| **GPU2Pass, HEVC** | 31.1 s | 91.2 | 78.5 | 4 of 4 |
| **GPU2Pass, H.264** | 30.6 s | 89.4 | 74.9 | 4 of 4 |
| Video Shrink, GPU H.265 | 40.1 s | 88.2 | 58.8 | 4 of 4 |
| Video Shrink, GPU, H.264 | 21.0 s | 87.7 | 60.1 | 4 of 4 |
| CompressO, GPU, H.264 | 34.1 s | 87.2 | 65.7 | 4 of 4 |
| HandBrake, Social preset, H.264 | 29.2 s | 85.6 | 64.3 | 4 of 4 |
| HandBrake, by hand, H.264 | 49.0 s | 82.7 | 48.2 | 4 of 4 |
| FFmpeg, 2-pass, H.264 | 29.7 s | 82.5 | 49.0 | 4 of 4 |
| FFmpeg, GPU, H.264 | 15.6 s | 81.9 | 43.1 | 3 of 4 |
| CompressO, CPU, H.264 | 57.7 s | 81.5 | 50.0 | 4 of 4 |

<sub>Time for all four films together, RTX 5070 Ti and Ryzen 9 9950X. [How this was measured](docs/benchmarks.md#against-other-programs-below-10-mb), with more comparisons</sub>

## Features

<img src="images/start.webp" alt="Start page with Smart 2-Pass, Target size and Editor as large cards, more jobs and recent videos below" width="100%">

### Record your screen

<img src="images/record.webp" alt="A running recording with levels for PC sound and microphone, replay buffer and recent recordings" width="100%">

Record the screen, a window or a region, with PC sound and microphone on separate tracks. The replay buffer keeps the last 15 seconds to 10 minutes, so you can save a moment after it happened. Nothing is recorded until you start it.

### Hit a target size

<img src="images/target-size.webp" alt="Target size: four videos on the left are each set to 10 MB. Original and result share the picture, the score of 94 is on the right." width="100%">

Say how big the file may get, for example 10 MB, and see original and result side by side before you start. Format, resolution, frame rate, picture and sound are automatic, or yours to set. Works for a single clip or for a whole folder at once.

### Let folders take care of themselves

<img src="images/watch.webp" alt="A watched folder with 17 videos as pictures, four are done and up to 89 percent smaller. On the left, every subfolder shows what is done and what is still open" width="100%">

Pick the folder your recordings land in. New videos in it get smaller by themselves, with their own settings for each folder. You see all its videos as pictures, with what is done and what is still open, and replace all finished originals with one button.

### Share a clip in two clicks

Right-click a video, press **Share …**, then <kbd>Ctrl</kbd> + <kbd>V</kbd> in Discord or WhatsApp. GPU2Pass makes it fit the size limit and tells you beforehand how it will look. In a game, one key does all of it with your last replay. Nothing is uploaded.

### Find the best moments

<img src="images/highlights.webp" alt="A long recording with two loud moments marked on the timeline" width="100%">

Highlights plays your recording right away, goes through long ones and marks loud and lively moments. Keep or discard each one, then save them as clips, put them in the queue or build a film cut to the beat of your music. Or skip the search and pick the moments yourself. All of this happens on your computer, without uploads.

If you like, a small AI model on your own PC describes your clips and puts the best ones first. It is optional and not part of the installer: one click downloads it (3.4 GB), one click removes it. It can be wrong, so it marks its guesses.

### An AI that knows your clips

Ask it which clip was the funniest, let it suggest titles, or attach a clip and ask what happens in it. You can watch it think. It also gives your clips proper names, with the best line someone said and the friends who were there, and you see every name before anything changes.

You decide how it writes: your own rules, a different style for every game, a larger model if your graphics card has room for it. All of this stays on your PC.

### Subtitles all by themselves

GPU2Pass writes down what is said in your clip and puts finished subtitles on it, word by word if you like, glowing or moving, and with a colour for every voice. When two people talk at once, both are shown. Correct a misheard name once and it is right everywhere, or type right in the picture. Or cut by text: select a sentence, press <kbd>Del</kbd>, and it is gone from the film.

Speech recognition is optional, runs only on your PC and works without a graphics card. One click downloads it (543 MB), one click removes it. With loud game sound or several people at once it mishears more often.

### All your videos in one place

<img src="images/library.webp" alt="Library with twelve videos as large thumbnails, folders and tidy-up tools on the left" width="100%">

The library shows your folders with previews, search, stars and collections. Type what happened or what was said, and one click plays the clip from exactly there. Whenever you open a file anywhere in GPU2Pass, you pick it from here too. It finds the largest files and duplicates, and renames or sorts files with a preview and undo. It also brings back clips from this day a month or a year ago, plays a random one, and looks back on your month or year.

### Video editor

<img src="images/editor.webp" alt="The video editor plays four clips with titles above a timeline with video and audio tracks." width="100%">

Multiple video and audio tracks, titles, transitions, keyframes, masks, motion tracking, speed curves and multicam. Colour correction and keying are included. Emphasise a moment with a zoom, slow motion or freeze frame and a matching sound in two clicks. Export for YouTube, Discord or WhatsApp with one click.

### Find the right quality first

<img src="images/test-bench.webp" alt="Test bench: the same video in AV1 and HEVC at three quality levels each, with estimated size, saving and measured VMAF" width="100%">

The test bench shrinks a short part of your video at several quality levels. You see the estimated size and the measured quality, compare the picture, and use the level you like with one click. A blind test tells you whether you can really see the difference.

### Tools for everyday video jobs

<img src="images/tools.webp" alt="Tools workspace with 29 helpers, from repairing a video to converting 360-degree footage" width="100%">

### Everything else you need around it

<table>
<tr>
<td width="50%"><img src="images/color.webp" alt="Colour controls next to a night landscape with a cinema look" width="100%"></td>
<td width="50%"><img src="images/crop.webp" alt="A portrait crop frame over a landscape video" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>Colour, looks and your own LUTs with live preview</sub></td>
<td align="center"><sub>Crop, rotate, 9:16 for shorts</sub></td>
</tr>
<tr>
<td width="50%"><img src="images/audio.webp" alt="Audio workshop with a large waveform" width="100%"></td>
<td width="50%"><img src="images/converter.webp" alt="Converter listing for each file what stays unchanged" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>Cut audio, match loudness, remove noise</sub></td>
<td align="center"><sub>Convert formats, lossless where possible</sub></td>
</tr>
<tr>
<td width="50%"><img src="images/system-load.webp" alt="Live graphs for graphics card, encoder, decoder and processor while encoding" width="100%"></td>
<td width="50%"><img src="images/export.webp" alt="Export dialog with presets for YouTube, Discord and WhatsApp" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>See live what is holding things back</sub></td>
<td align="center"><sub>Export presets for every purpose</sub></td>
</tr>
<tr>
<td width="50%"><img src="images/difference.webp" alt="Almost black difference picture" width="100%"></td>
<td width="50%"><img src="images/history.webp" alt="History with four finished files and 327.1 MB saved" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>Difference view: black means identical</sub></td>
<td align="center"><sub>History with everything you saved</sub></td>
</tr>
<tr>
<td width="50%"><img src="images/search.webp" alt="Search field listing actions and settings for the word audio" width="100%"></td>
<td width="50%"><img src="images/light.webp" alt="The same window in the light theme" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>Find every function with Ctrl + K</sub></td>
<td align="center"><sub>Light, dark or black, in your own colour</sub></td>
</tr>
<tr>
<td width="50%"><img src="images/settings.webp" alt="Settings with eight pages, here colours, size and spacing" width="100%"></td>
<td width="50%"><img src="images/updates.webp" alt="Updates page with the installed version and automatic updates" width="100%"></td>
</tr>
<tr>
<td align="center"><sub>All app settings in one place, with search</sub></td>
<td align="center"><sub>Updates itself when you close it</sub></td>
</tr>
</table>

<details>
<summary><b>All features</b></summary>

<br>

**Recording**
- Screen, window or region in AV1, HEVC or H.264, 15 to 240 frames per second
- PC sound and microphone as separate tracks, or the sound of a single program
- Replay buffer, markers, schedule, automatic splitting, camera picture
- One key to save the replay and get it ready to share

**Library and highlights**
- Previews, search, stars, collections, notes
- Clips from this day in earlier months and years, random clip, play all in a row, monthly and yearly recap
- Find large files and duplicates, rename (<kbd>F2</kbd>) and sort with undo
- Find loud and lively moments, your own sounds or on-screen signs, cut out loading screens
- Or watch the recording and pick the moments by hand, with a preview before you save
- Optional AI on your own PC that describes clips step by step, ranks them and can look at new ones while you are away
- Let the AI name clips, with preview and undo, in your own style and different for every game
- Chat with the AI about your clips and read how it came up with a title
- Search by content: what was seen and what was said
- Pick videos, music and images from the library everywhere, with previews and filters

**Shrinking**
- Takes almost any video: MKV, MP4, MOV, AVI, WMV, DVD, DV, MPG, TS, FLV, WebM, ProRes, GIF and many more, up to 8K
- Old recordings from camcorder, DVD and TV without stripes
- Target by quality, percentage or bitrate
- Target size: fit one video or a whole list into a limit in MB, with a comparison before you start
- Share a clip for Discord or WhatsApp, straight to the clipboard, also from Windows Explorer
- Queue with folders and subfolders, move, copy and rename files and whole folders in it, all with undo
- Summary when the queue is done, milestones for the space you saved
- Watched folders with their own settings, their videos as pictures and a log. Recordings you missed are picked up later
- See for every subfolder what is done and what is still open, exclude single ones
- Ready right after a restart, even with many videos on a network drive
- Pause at any time
- Recognises videos it has already shrunk, even after renaming. You can also mark videos as done yourself
- Three questions, one fitting suggestion
- Several versions of a file in one go
- Work only at night, pause for games, on battery or when the card gets hot
- Carries on after a crash or power cut
- Command line and batch files
- Quality series, blind test and graphics card test
- Rules for new files, file names from a pattern, find duplicates
- Start at a set time, put the PC to sleep when done
- Compare original and result with a slider, side by side or as a difference, and save the comparison as an image
- Bitrate graph that follows playback
- 10-bit and HDR
- Estimate for every video whether shrinking is worth it
- Replace the original only if enough space was saved and the quality is right
- Replace many originals with one button, after a look at every pair

**Picture**
- Crop by hand or by numbers, rotate, mirror, detect black bars
- Colour controls, looks, custom LUTs, vignette, film grain
- Pixelate areas, watermark, text, stabilisation
- Restore old videos, colour curves, white balance, straighten fisheye and horizon
- Upscale to 2×, 1440p or 4K with a classic method

**Cutting and converting**
- Cut without re-encoding
- Join files, create GIF and WebP
- MP4, MKV, MOV, WebM, TS, AVI plus MP3, M4A, Opus, FLAC and WAV
- Change the container without quality loss, GIF with a size limit, 360-degree footage to a normal picture
- Repair videos, edit tracks and subtitles, remove private details, split into parts

**Editor**
- Automatic subtitles in 16 looks with glow and motion, a colour for every voice, several languages in one video, several people at once, with or without AI, type right in the picture, set every word by ear, edit by text, cut out ums and pauses
- Fast export with Turbo at the quality you choose
- Write down what is said in a video, save it as SRT, VTT or text
- Title templates, slow zoom and pan, freeze frame, speed changes
- Cut out silence, split at scenes, chapters for YouTube
- Quieter music during speech, markers on the beat, vertical version
- Masks, blurring with tracking, speed curves, multicam, word-by-word subtitles
- Emphasise a moment, 20 sound effects, colour emojis, zoom to the beat
- Earlier versions of your project, also after a crash

**Audio**
- Presets, equaliser, de-esser, noise gate, hum removal, reverb and echo
- Loudness for YouTube, Spotify, podcasts and TV
- Mix the tracks of a recording, record a voice-over
- Join songs to a mix, repair spots, audiobooks with chapters, read text aloud

**Handling**
- Search all actions and settings with <kbd>Ctrl</kbd> + <kbd>K</kbd>, built-in help with search
- Light, dark, black and high contrast, your own accent colour, larger text
- Small window, custom shortcuts, statistics
- Updates itself when you close it, or only when you ask
- Can be operated by Claude, Codex and other AI apps from the chat, off by default
- Custom profiles, undo, history that exports to Excel
- Diagnostic report without names and paths for bug reports

Stabilisation, text overlays, burned-in subtitles and WebP also need a full ffmpeg on your computer.

</details>

## Questions

<details>
<summary><b>Are my videos uploaded anywhere?</b></summary>
<br>
No. Encoding and measuring run entirely on your computer. The app itself goes online for two things only:

- **Updates.** Once a day at most, it asks GitHub for the latest version, downloads it if there is one and installs it when you close the app. You can switch that off under Settings → Updates and about.
- **The optional AI and speech recognition.** Only if you click install, GPU2Pass downloads them, larger models and the speed pack from Hugging Face and GitHub. After that they work without internet.

If you switch on AI control and connect an app such as Claude or Codex, that app sees file names and details of your videos. When it looks into a video, single pictures go to its provider. AI control is off by default.
</details>

<details>
<summary><b>Does it work with AMD or Intel?</b></summary>
<br>
No, shrinking needs the encoder of an NVIDIA card.
</details>

<details>
<summary><b>Is the app available in English?</b></summary>
<br>
Yes. GPU2Pass speaks English and German and follows your Windows language. You can switch under Settings → General.
</details>

<details>
<summary><b>Where is the source code?</b></summary>
<br>
GPU2Pass is not open source at the moment. A release is planned for later, without a date yet.
</details>

## Help and feedback

- [Website](https://www.gpu2pass.com): try the blind test, turn a video in 3D and estimate what your own videos would weigh
- [User guide](docs/guide.md): every step from the first video to whole folders
- [Troubleshooting](docs/troubleshooting.md): messages and what to do about them
- [Changelog](CHANGELOG.md): what is new
- [Open an issue](../../issues/new/choose): bugs, ideas and reports about your graphics card

## License

© 2026 B4turnatur. All rights reserved, see [LICENSE](LICENSE). Images and texts on this page may not be reused without permission. The source code of the open source parts, such as FFmpeg, is in `GPU2Pass-Third-Party-Sources.zip` on every [release page](https://github.com/B4turnatur/GPU2Pass/releases/latest).

NVIDIA, NVENC and GeForce are trademarks of NVIDIA Corporation. GPU2Pass is an independent project.
