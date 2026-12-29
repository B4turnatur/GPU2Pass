# Benchmarks

[Back to the project page](../README.md) · [User guide](guide.md) · [Troubleshooting](troubleshooting.md)

All measurements ran on one computer: GeForce RTX 5070 Ti, Ryzen 9 9950X (16 cores), Windows 11. Other hardware and other videos give other numbers. [VMAF](https://github.com/Netflix/vmaf) was measured on every frame, and "weakest second" is the lowest average of any single second. MB are counted as in the app and in Windows.

## GPU2Pass and 2-pass encoding on the CPU

| 60 s of 1440p60 | Time | File size | Average VMAF | Weakest second | Seconds below 90 |
|---|--:|--:|--:|--:|--:|
| **GPU2Pass, HEVC** | **5.3 s** | 112.8 MB | **94.0** | **90.7** | **0** |
| x265 medium, 2-pass | 149.9 s | **110.4 MB** | 93.7 | 86.2 | 7 |
| **GPU2Pass, AV1** | **6.3 s** | **84.7 MB** | 93.4 | **91.0** | **0** |
| SVT-AV1 preset 6, 2-pass | 114.6 s | 91.4 MB | **94.4** | 86.8 | 7 |
| **GPU2Pass, H.264** | **6.1 s** | **138.5 MB** | 94.0 | **90.4** | **0** |
| x264 medium, 2-pass | 33.1 s | 143.0 MB | **94.6** | 89.3 | 2 |

**Method**
- Source: 60 seconds of a real game recording, H.264, 2560×1440, 60 fps, 64 Mbit/s
- CPU: ffmpeg with real 2-pass encoding, time of both passes together, one run each
- GPU: GPU2Pass 7.2.0 in Turbo mode, target VMAF 93, middle value of three runs
- The CPU encoders got the bitrate an earlier version of GPU2Pass had ended up with. Today the AV1 file of GPU2Pass is 5% smaller than the one by SVT-AV1, x265 stays 6% below GPU2Pass.
- VMAF was measured afterwards on all 3,600 frames of every file, always with the same tool.

**Limits:** This is one clip and one preset per CPU encoder. Faster CPU presets take less time but compress worse, slower ones the other way round.

## GPU2Pass, fixed quality and fixed bitrate

All methods used the same graphics card and the same AV1 encoder.

| Method | Size | Time | Average VMAF | Weakest second | Seconds below 90 |
|---|--:|--:|--:|--:|--:|
| **GPU2Pass Turbo, target 93** | **213 MB** | **13.9 s** | 93.6 | **91.0** | **0** |
| Fixed quality level (CQ 38.5) | 224 MB | 51.7 s | 94.3 | 87.1 | 13 |
| Fixed bitrate (VBR) | 218 MB | 51.5 s | 92.9 | 80.8 | 41 |
| Fixed bitrate, 1.5× as high | 325 MB | 51.4 s | 96.0 | 88.5 | 8 |
| Fixed bitrate, 1.75× as high | 377 MB | 51.4 s | **96.8** | 90.5 | **0** |

**Method**
- Source: a mixed game recording, H.264, 2560×1440, 60 fps, 162 seconds, 62 Mbit/s, 9,743 frames
- Measured in December 2026 with GPU2Pass 7.2.0 (Turbo, AV1, 10 bit). The other two methods ran in 8 bit.
- Fixed quality and fixed bitrate ran with the most thorough encoder preset (P7). Faster presets take less time.
- File sizes are the picture track only, without sound.

**Limits:** This is one clip. With a very uniform recording the gap was much smaller in an older test: fixed bitrate needed about 19% more space for similar weak spots.

## Against other programs, below 10 MB

Discord and many others stop at 10 MB. Every program got the same four films and had to bring each one below that limit.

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

**Method**
- Four free films: Charge (Blender Studio, CC BY 4.0, 45 s in 4K), Big Buck Bunny (Blender Foundation, CC BY 3.0, 60 s in 1080p60), Tears of Steel (Blender Foundation, CC BY 3.0, 40 s), WING IT! (Blender Studio, CC BY 4.0, 45 s)
- Limit: 10,000,000 bytes per film, with sound
- GPU2Pass 7.2.0, Video Shrink 1.1.0, CompressO 4.3.0, HandBrake 1.12.0, FFmpeg from January 2026
- Films and settings of the others follow the [public test by Video Shrink](https://github.com/KingMrock/video-shrink/tree/main/benchmarks). GPU2Pass ran in the Target size workspace with its defaults, we only switched the format.
- Time from start to end of the program, all four films added up, middle value of three runs, two for CompressO
- VMAF 0.6.1 on every frame. Smaller pictures were scaled up to the size of the source.
- Corrected on 28 December 2026: the VMAF values for Video Shrink and HandBrake were about one point too low because of a mistake in our measurement.

**Limits:** Four short films and no game recordings. Every program may use all 16 cores here, on small processors the CPU versions fall further behind. The time of GPU2Pass includes everything, even choosing the resolution.

## Against other programs, same quality

| 30 s of 1440p60, AV1 | Time | File size | Average VMAF | Weakest second | Seconds below 90 |
|---|--:|--:|--:|--:|--:|
| **GPU2Pass, AV1, goal 93** | **3.3 s** | 53.0 MB | 93.7 | 91.1 | **0** |
| **GPU2Pass, AV1, goal 95.7** | **3.3 s** | 67.6 MB | 96.2 | **94.3** | **0** |
| HandBrake, GPU, AV1, CQ 38 | 7.5 s | **48.7 MB** | 93.4 | 89.5 | 2 |
| HandBrake, CPU, SVT-AV1, RF 40 | 17.3 s | 56.1 MB | 94.3 | 89.4 | 2 |
| chunk-encoder, GPU, AV1 | 79.9 s | 68.1 MB | **96.5** | 92.3 | **0** |
| sptenc, GPU, AV1 | 149.8 s | 52.6 MB | 93.2 | 89.3 | 2 |

**Method**
- Source: 30 seconds of a real game recording, H.264, 2560×1440, 60 fps, even frame spacing, without sound
- GPU2Pass 7.2.0, HandBrake 1.12.0, sptenc 0.2.0, chunk-encoder 1.1.0
- GPU2Pass, sptenc and chunk-encoder were given the quality 93. chunk-encoder lands above it and writes a larger file, so GPU2Pass is there a second time with a goal of 95.7 and the same file size: equally good, in seconds instead of more than a minute. For HandBrake we tried levels until the average came close.
- Time from start to end of the program. sptenc and chunk-encoder ran once, the others three times.
- VMAF 0.6.1 on all 1,800 frames, always with the same tool

**Limits:** One clip. At the same file size, chunk-encoder is slightly ahead on average with five of six metrics, GPU2Pass is ahead in the weakest second with five of six. HandBrake writes 8 bit here, the others 10 bit. HandBrake on the graphics card makes the smallest file, but two of its seconds fall below 90. With the newer VMAF v1, GPU2Pass and sptenc are level, 95.1 against 94.9. The very first start after installing takes GPU2Pass about 9 seconds longer, once. chunk-encoder did not recognise our card and switched to the processor (172 s), so we corrected that check in its favour.

## Against HandBrake on the same graphics card

| 162 s of 1440p60, AV1 | Time | Size | Average VMAF | Weakest second | Seconds below 90 |
|---|--:|--:|--:|--:|--:|
| **GPU2Pass, target 93** | **13.9 s** | 213 MB | 93.6 | **91.0** | **0** |
| HandBrake, CQ 38 | 33.2 s | 204 MB | **93.8** | 86.9 | 15 |
| HandBrake, CQ 39 | 33.3 s | **187 MB** | 93.0 | 85.8 | 32 |

**Method**
- Source: a mixed game recording, H.264, 2560×1440, 60 fps, 162 seconds, 9,743 frames, without sound
- HandBrake 1.12.0 with NVENC AV1 and its default preset, middle value of three runs each, GPU2Pass 7.2.0
- HandBrake has no quality target. We tried levels until the average matched.

**Limits:** One clip. At the same average, HandBrake's file is about 5% smaller. With the newer VMAF v1, GPU2Pass has 2 seconds below 90 here and HandBrake 21. GPU2Pass writes 10 bit, HandBrake 8 bit here.

## Speed by resolution

Complete export in Turbo mode. "10×" means ten minutes of video take one minute.

| Video | AV1 | HEVC | H.264 |
|---|--:|--:|--:|
| 1080p, 60 fps | 15.0× | 16.5× | 16.5× |
| 1440p, 60 fps | 11.6× | 15.2× | 14.3× |
| 4K, 60 fps | 6.5× | 8.0× | 6.9× |

Measured with GPU2Pass 7.2.0, middle value of several runs, the 4K values on an upscaled clip. At the same target, HEVC files were about 31% larger than AV1, H.264 files about 63%, on average over four game recordings.
