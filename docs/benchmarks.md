# Benchmarks

[Back to the project page](../README.md) · [User guide](guide.md) · [Troubleshooting](troubleshooting.md)

All measurements ran on one computer: GeForce RTX 5070 Ti, Ryzen 9 9950X (16 cores), Windows 11. Other hardware and other videos give other numbers. [VMAF](https://github.com/Netflix/vmaf) was measured on every frame, and "weakest second" is the lowest average of any single second.

## GPU2Pass and 2-pass encoding on the CPU

| 60 s of 1440p60 | Time | File size | Average VMAF | Weakest second | Seconds below 90 |
|---|--:|--:|--:|--:|--:|
| **GPU2Pass, HEVC** | **6.9 s** | 123.6 MB | **94.4** | **91.3** | **0** |
| x265 medium, 2-pass | 149.9 s | **115.8 MB** | 93.7 | 86.2 | 7 |
| **GPU2Pass, AV1** | **7.6 s** | **94.2 MB** | 93.8 | **90.2** | **0** |
| SVT-AV1 preset 6, 2-pass | 114.5 s | 95.9 MB | **94.4** | 86.8 | 7 |
| **GPU2Pass, H.264** | **8.0 s** | 151.1 MB | 94.4 | **91.9** | **0** |
| x264 medium, 2-pass | 33.1 s | **149.9 MB** | **94.6** | 89.3 | 2 |

**Method**
- Source: 60 seconds of a real game recording, H.264, 2560×1440, 60 fps, 64 Mbit/s
- CPU: ffmpeg with real 2-pass encoding, time of both passes together, one run each
- GPU: GPU2Pass 4.1.1 in Turbo mode, target VMAF 93, middle value of three runs
- The CPU encoders got the bitrate GPU2Pass had ended up with. x265 stayed 6% below it.
- VMAF was measured afterwards on all 3,600 frames of every file, always with the same tool.

**Limits:** This is one clip and one preset per CPU encoder. Faster CPU presets take less time but compress worse, slower ones the other way round.

## GPU2Pass, fixed quality and fixed bitrate

All methods used the same graphics card and the same AV1 encoder.

| Method | Size | Time | Average VMAF | Weakest second | Seconds below 90 |
|---|--:|--:|--:|--:|--:|
| **GPU2Pass Turbo, target 93** | 226 MB | **14.6 s** | 93.7 | **90.2** | **0** |
| Fixed quality level (CQ 38.5) | 228 MB | 51.7 s | **94.3** | 87.1 | 13 |
| Fixed bitrate (VBR) | **222 MB** | 51.5 s | 92.9 | 80.8 | 41 |
| Fixed bitrate, 1.5× as high | 329 MB | 51 s | 96.0 | 88.5 | 8 |
| Fixed bitrate, 1.75× as high | 381 MB | 51.4 s | 96.8 | 90.5 | 0 |

**Method**
- Source: a mixed game recording, H.264, 2560×1440, 60 fps, 162 seconds, 62 Mbit/s, 9,743 frames
- Measured in December 2026 with GPU2Pass 4.1.2 (Turbo, AV1).
- Fixed quality and fixed bitrate ran with the most thorough encoder preset (P7). Faster presets take less time.

**Limits:** This is one clip. With a very uniform recording the gap was much smaller in an older test: fixed bitrate needed about 19% more space for similar weak spots.

## Speed by resolution

Complete export in Turbo mode. "10×" means ten minutes of video take one minute.

| Video | AV1 | HEVC | H.264 |
|---|--:|--:|--:|
| 1080p, 60 fps | approx. 13× | approx. 13× | approx. 13× |
| 1440p, 60 fps | 10.0–10.6× | 12.3× | 9.9× |
| 4K, 60 fps | 5.8× | 6.9× | 5.5× |

Measured with versions 3.1 and 3.2, the 4K values on an upscaled clip. At the same target, HEVC files were about 31% larger than AV1, H.264 files about 57%.
