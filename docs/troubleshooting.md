# Troubleshooting

[Back to the project page](../README.md) · [User guide](guide.md) · [Benchmarks](benchmarks.md)

## Installing

**Windows warns about the installer.** The installer is not signed yet, so Windows doesn't know the publisher. Only use the file from the [release page](https://github.com/B4turnatur/GPU2Pass/releases/latest) and compare its checksum before you run it. In PowerShell:

```powershell
Get-FileHash "$HOME\Downloads\GPU2Pass-Setup.exe"
```

The value must match the SHA-256 on the release page. If it doesn't, delete the file.

**Where is it installed?** In `%LOCALAPPDATA%\Programs\GPU2Pass`, for your user account only. Remove it under Windows → Apps.

**The update didn't work.** Your current version is still there, nothing was mixed up. Usually GPU2Pass was still open in a second window. Close it and try again, or run the new installer by hand. If the app says that this copy can't update itself, it was not installed with the installer.

**The update stays at 0 %.** The installer waits until the old version has closed completely, for up to 90 seconds. After that it tells you what is in the way.

## Graphics card

| Message | What to do |
|---|---|
| The NVIDIA driver is too old | Install driver 610 or newer and restart GPU2Pass. |
| No suitable NVIDIA graphics card found | GPU2Pass needs an NVIDIA card with a video encoder. On laptops with two graphics chips, check that the NVIDIA chip is switched on. |
| This graphics card can't do AV1 | AV1 needs an RTX 40 or newer. GPU2Pass uses HEVC instead. |

**All encoder slots are in use.** Recording tools such as OBS or NVIDIA Instant Replay use the same encoder. Stop them and try again.

**Video memory is full.** Close games and other programs that use the graphics card. Turbo adapts to the free memory when it starts, 4K needs the most.

## Results

**An AVI file stutters after shrinking.** Versions up to 6.5.0 lost frames in many AVI files with DivX or Xvid. Update GPU2Pass and shrink the original again.

**Not enough space.** Some old files need a temporary copy. GPU2Pass uses the drive with more free space, either the one with your Windows temp folder or the one with the output.

**The result was discarded.** *Keep only if smaller* is on and the new file didn't save enough. The original was probably compressed well already.

**The original was not replaced.** GPU2Pass keeps the original whenever the result could not be checked, missed the quality target or didn't save enough. The reason is shown with the result.

**It says the file already exists.** Under **Output**, choose what should happen: number the files, skip or overwrite them, or change the name suffix.

**A finished video counts as not done.** If the result wasn't smaller, GPU2Pass kept the original, and that stays open. If the signature is missing, right-click the video in the library and choose **Sign …**.

**Signing videos takes long.** Update to 7.4.0 or newer, there it takes about a second or less per video, on a network drive too. Only a few unusual files still have to be copied first, GPU2Pass does that by itself.

**GPU2Pass refuses to sign an NVIDIA recording.** This happened up to 7.3.0. The file stayed unchanged. Update to 7.4.0 or newer and sign it again.

**The cut starts too early.** *Cut only* copies the video, so it can only start at a keyframe. Use *Smart 2-Pass* or *Simple encode* for a cut on the exact frame.

**The comparison looks shifted by one frame.** This can happen with cuts or variable frame rates. Correct it with the offset buttons in the comparison.

**HDR files are larger than expected.** VMAF rates HDR too high, so GPU2Pass aims higher for HDR videos to be on the safe side.

**Turkish sentences are missing from the text.** **Detect automatically** does not recognise Turkish. Choose **Turkish**, or **Several languages** if you also speak others in the same video (7.5.0 or newer). For a video that is already written down, click **Transcribe again** at the bottom of the window.

**WebP, stabilisation, text overlays or burned-in subtitles are missing.** They need a full ffmpeg on your computer, in `C:\ffmpeg\bin` or in the PATH. Titles in the editor work without it.

## Reporting a bug

1. Open **Settings → Updates and about → Diagnostic report** in the app. Names and paths are already replaced, and nothing is sent.
2. Read it through and press **Copy**.
3. Paste it into a new [issue](https://github.com/B4turnatur/GPU2Pass/issues/new/choose) and describe what happened.
