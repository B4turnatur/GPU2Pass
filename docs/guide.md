# User guide

[Back to the project page](../README.md) · [Troubleshooting](troubleshooting.md) · [Benchmarks](benchmarks.md)

**On this page:** [First video](#your-first-video) · [Pick a job](#pick-a-job) · [Pick a target](#pick-a-target) · [Check the result](#check-the-result) · [Target size](#target-size) · [Share a clip](#share-a-clip) · [Whole folders](#whole-folders) · [Watch folders](#watch-folders) · [Originals](#keep-or-replace-originals) · [Signature](#signature) · [Editor](#video-editor) · [Audio and formats](#audio-and-formats) · [Tools](#tools) · [Test bench](#test-bench) · [Record](#record) · [Library](#library) · [Highlights](#highlights) · [AI on your PC](#the-ai-on-your-pc) · [AI control](#ai-control) · [Settings and updates](#settings-and-updates) · [Shortcuts](#shortcuts)

The bar on the left switches between the workspaces. The start page shows the three main jobs, Smart 2-Pass, Target size and Editor, with the others below. You can drop a video straight onto a card. The cog at the bottom left opens the settings for the whole app. The question mark at the top right opens the built-in help.

## Your first video

1. Drag a video into the window. Folders work too.
2. Pick the profile **Turbo 3.0 – VMAF 93, only if smaller**. It keeps the result only if it is smaller than the original.
3. Press **Start**.

The new file is saved next to the original with `.g2p` in its name, for example `clip.g2p.mkv`. The original stays as it is.

Not sure about the quality? Move the playhead to a difficult spot and press **Preview**. GPU2Pass encodes a few seconds with your current settings and opens the comparison.

The queue also shows a rough estimate for every file, such as *much smaller* or *hardly worth it*. The **⋯** menu above the queue sorts by expected saving or skips what is hardly worth it. A preview gives you a real measurement.

## Pick a job

| Job | Use it to |
|---|---|
| **Smart 2-Pass** | shrink a video to the quality you choose |
| **Simple encode** | use a fixed quality or bitrate, or change speed, colour, text and other picture settings |
| **Cut only** | cut without re-encoding. It takes seconds, but the start snaps to the keyframe before it |
| **Audio only** | save the sound as MP3, M4A, Opus, FLAC or WAV |
| **GIF / WebP** | make a short animated picture |
| **Join** | put all videos in the queue into one file |

## Pick a target

With Smart 2-Pass you choose what matters most.

| Target | Good for |
|---|---|
| **Quality (VMAF)** | most videos. 93 is the default, 95 is larger and closer to the original, 97 is for archiving |
| **Percent** | "make it half the size" |
| **Bitrate** | devices or platforms with a fixed limit |

Quality is measured with VMAF. If you trust SSIMULACRA 2 more, switch to it with **Measure quality with** in the advanced settings of Smart 2-Pass. It has its own scale, 60 is the default. It is stricter, so fast games get much larger. It works with Turbo and SDR videos. **CVVDP** is the third choice: it also looks at colour and flicker and works with HDR too. Its scale goes up to 10, and 9.55, the default, gives files about as large as VMAF 93.

**Nicer calm scenes** gives calm pictures more quality and fast motion a little less. The file stays about the same size. It is off by default, compare both on one of your own clips.

Need a certain size in MB, for example for an upload limit? Use [Target size](#target-size).

**Turbo** works with the quality target and handles sources up to 8K. If Turbo can't process a file, GPU2Pass tells you why and leaves it unchanged. Switch Turbo off for the smallest files.

**Which files work?** Almost all of them: MKV, MP4, MOV, AVI, WMV, MPG, VOB, TS, MTS, FLV, WebM, 3GP, MXF, GIF and many more. If GPU2Pass doesn't know the file extension, drag that single file in and it recognizes the content. Some old files need a moment of preparation and free disk space of about their own size. Transparency is lost.

**Which video format?**

| Format | File size | Plays on |
|---|---|---|
| AV1 | smallest | current devices and browsers |
| HEVC (H.265) | about 31% larger in our test | most TVs and phones from recent years |
| H.264 | about 57% larger in our test | almost everything |

Choose MP4 as the file type for phones and TVs.

## Check the result

Click a finished file and press **Compare**, or press <kbd>V</kbd>.

- **Slider**, **Side by side** or **Difference** with <kbd>1</kbd>, <kbd>2</kbd> and <kbd>3</kbd>
- Zoom with the mouse wheel, move with the right mouse button
- <kbd>X</kbd> switches between only the original and only the result. Differences are easiest to spot that way.
- <kbd>L</kbd> repeats four seconds around the current spot, <kbd>,</kbd> and <kbd>.</kbd> change the speed, <kbd>T</kbd> switches the sound
- <kbd>F</kbd> or a double-click shows it in full screen
- <kbd>Ctrl</kbd> + <kbd>S</kbd> saves the comparison as a picture

In the difference view, black means identical. Faint outlines along edges are normal for compressed video.

## Target size

For a video that has to fit a limit, for example 10 MB.

<img src="../images/target-size.webp" alt="Target size with a list of four videos, the picture split between original and result, the timeline and the size ruler below" width="100%">

1. Open **Target size** in the bar on the left and pick a size: drag the ruler, press one of the marks or type a number.
2. Drop a video onto it. After a few seconds you see the original on the left and the result on the right.
3. Press <kbd>Space</kbd> to let both play, scroll to zoom in, and drag the line to compare.
4. Happy with it? Start. The file stays below the limit.

- Everything is automatic at first. On the right you can choose the format, resolution, frame rate (up to 120 fps), picture, sound and file name yourself.
- Not enough room for a good picture? Shorten the section, that helps the most.
- H.264 plays everywhere. HEVC and AV1 look better at the same size, if the other side can play them.

**Many videos at once:** Drop several videos or whole folders onto it, or add them with the buttons above the list on the left. Each one shows beforehand how it will look, for example **Looks good**, **Gets blurry** or **Too long for 10 MB**. The size and format apply to **All**. Switch to **Only this one** to give a single video its own. The big button then does them one after the other, and all results end up in the clipboard together.

## Share a clip

1. Right-click a video and press **Share …**. You can also drop a video onto **For sharing** on the start page.
2. Pick where it goes, for example Discord with 10 or 20 MB, and which part: all of it, the last 15, 30 or 60 seconds, or drag the handles.
3. Press **Share**, then <kbd>Ctrl</kbd> + <kbd>V</kbd> in Discord or WhatsApp.

- The window says beforehand how the clip will look. If it would get blurry, it suggests a shorter part.
- A video that already fits is not encoded again.
- Shared files are saved in `Videos\GPU2Pass\Shared` (`Geteilt` on a German Windows). Your original stays as it is, and nothing is uploaded.
- In Highlights, <kbd>T</kbd> shares exactly the selected moment.
- **From a game:** switch on **In-game keys** and the replay buffer under Record, then press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F6</kbd>. The progress is shown at the edge of the screen.
- **From Windows Explorer:** switch on **Offer in Explorer** in the settings, then right-click a video and choose **Share with GPU2Pass**.

## Whole folders

- Drag a folder into the queue. It stays a folder: click to fold it, double-click to go in, <kbd>Backspace</kbd> goes back. Videos that GPU2Pass has already shrunk are skipped.
- Right-click a folder to process only this one, skip it, sort it or give all its files a profile.
- The button next to **⋯** opens the **large list** with columns you can sort. <kbd>Esc</kbd> closes it.
- Drag files onto a folder to move them, hold <kbd>Ctrl</kbd> to copy. <kbd>F5</kbd> looks for new files.
- Copy videos or folders in Windows Explorer and press <kbd>Ctrl</kbd> + <kbd>V</kbd> to add them to the queue.
- **Rename folder …** and **Move folder to …** in a folder's right-click menu change the folder on your drive, with everything in it. This works across drives too: the old folder goes only after everything has been copied and compared.
- When the queue is done, a summary shows what you saved. Switch it off under **Settings → Notifications**.
- <kbd>Del</kbd> only takes files off the list. <kbd>Ctrl</kbd> + <kbd>Del</kbd> puts the file itself into the recycle bin and always asks first. <kbd>Ctrl</kbd> + <kbd>Z</kbd> brings both back.
- **Work ahead:** while one video finishes, the next ones already start. Videos of up to five minutes even start before you click **Start**, as soon as they are in the list. Your originals are not touched before that, and GPU2Pass waits while a game runs in full screen or the PC is on battery. Switch it off under **Settings → Queue**.
- **Settings → Queue** can skip small or already efficient files and decides what happens at the end, for example shutting down the PC.
- New recordings can join by themselves, see [Watch folders](#watch-folders).
- **Settings → Queue → Rules for new files** picks a profile automatically, for example for everything from 1440p up.
- The **⋯** menu above the queue finds duplicate videos, saves and loads the queue, and starts it at a set time.
- **This file only** at the top right gives a single file its own settings. It appears as soon as there are two files in the queue.
- Right-click a file for **several versions**, for example one for the archive and one for Discord.
- **Settings → Hours and pauses** lets the queue run only at night and pauses it for games, on battery or when the card gets hot.
- After a crash or power cut, GPU2Pass offers to carry on at the next start.
- <kbd>F2</kbd> renames the selected video file itself. It also works in the editor, in Record and in the library. With several files selected, you rename them all with a pattern and a preview.
- Select several files with <kbd>Ctrl</kbd> or <kbd>Shift</kbd> and click. The right mouse button shows everything you can do with them.

## Watch folders

For recordings that should get smaller without you doing anything.

<img src="../images/watch.webp" alt="Watch with the videos of a folder as pictures, four are done, thirteen are still open. The subfolders on the left show their own numbers" width="100%">

1. Open **Watch** in the bar on the left, press **Add folder** and pick the folder your recordings land in. You can also drop it there.
2. Under **Settings**, choose how: **Smart 2-Pass**, **Target size**, one of your profiles, or **As set** to use what is set in Shrink. **All settings …** opens the rest.
3. That's it. New videos in it are processed while GPU2Pass is open. What was already there stays as it is.

- **Videos** shows everything in the folder as pictures, with what is done and what is still open. Double-click plays a video, <kbd>V</kbd> compares it with the original. Select several with <kbd>Ctrl</kbd> or <kbd>Shift</kbd> and click, then process them or replace their originals.
- **Subfolders:** the arrow next to a folder shows its subfolders, each with what is done and what is still open. Click one to see only its videos. Right-click, **Exclude** leaves a subfolder alone.
- **Catch up on missed videos** also takes what arrived while GPU2Pass was closed.
- You can leave out videos that are too small, too short or have a certain word in their name.
- **Original afterwards** keeps the original, replaces it, moves it to another folder or deletes it right away.
- **Check folder** shows what GPU2Pass has already shrunk there and what is still open. **Check all folders** does it for all of them.
- **Log** lists what was found and processed, and why something was left out.

## Keep or replace originals

Originals are never touched unless you ask for it. Under **Output** you can set:

- **Keep only if smaller**, with a minimum saving below which the result is discarded
- **Replace original**, optionally only from a certain saving and quality. The original goes to the recycle bin.
- If the result can't be checked or misses the quality target, the original always stays.
- **Delete directly, skip recycle bin**. The originals are then gone for good, so the app asks first.

**Many at once:** When two or more videos are done, **Replace … originals** appears next to **Start**. To replace only some, select them in the queue first. Target size has the same button below its list, Watch above the videos. A window first shows every video with its old and new size. Anything that doesn't match is not ticked, such as a cut-out part or an original that has changed since. Until you choose otherwise, the originals go to the recycle bin.

> [!WARNING]
> Watched folders run without questions. If you switch on **Delete right away** for a folder, its originals are gone for good as soon as the result is done.

## Signature

Finished videos carry a small signature, so GPU2Pass recognises them later, even after renaming or on another PC. In the library they have a badge and their own filter.

- It holds the version, date, format, quality and the size before, never names or paths.
- Switch it off under **Output → More about the output**.
- **Sign videos yourself:** in the library, right-click one or more videos and choose **Sign …**. Right-click a folder on the left for everything in it, or use **⋯ → Sign all videos …**. Videos that are not demonstrably from GPU2Pass get the badge **By hand** and count as done, so whole folders and Watch skip them. Don't sign originals you still want to shrink. **File … → Remove signature** takes the badge away again.
- For older videos, press <kbd>Ctrl</kbd> + <kbd>K</kbd> and search for **Sign existing videos**. Picture and sound stay exactly the same.
- It prevents mix-ups. It is not proof against deliberate forgery.

## Video editor

1. Drag clips into the timeline, or add them with **+ Files** and press **Place all**.
2. <kbd>S</kbd> splits, <kbd>Del</kbd> removes, <kbd>Shift</kbd> + <kbd>Del</kbd> removes and closes the gap, <kbd>T</kbd> adds a title, <kbd>Ctrl</kbd> + <kbd>D</kbd> adds a transition. To close a gap, click it and press <kbd>Del</kbd>.
3. The panel on the right has a tab each for picture, effects, audio and speed.
4. Press **Export …** and pick a preset. **Turbo** is already selected: a small file at a quality you can change under the details. Films with cuts, titles and subtitles are done fastest. With transitions, colours or effects it takes longer and needs some free disk space.

Right-click a clip to **cut out silence** or **split at scenes**. The project menu turns your markers into **chapters for YouTube**.

**Emphasise a moment:** put the playhead on it and press <kbd>E</kbd> or **Emphasise** above the timeline. Pick zoom, slow motion, freeze frame, shake or black and white, with or without sound. One <kbd>Ctrl</kbd> + <kbd>Z</kbd> undoes it, and you can still change every part.

**Extras** on the left holds 20 sound effects and emojis. For a zoom on every beat, select the clip with the music, press **Find the beat …**, then **Zoom to the beat …**.

**Automatic subtitles:** open **Subtitles** on the left and press **Automatic subtitles…**. Pick a look and how many people are talking. The first time, GPU2Pass asks whether to download speech recognition. Then read through once, names are often misheard:

- Click a subtitle in the list to correct it. **On to the next one** or <kbd>Ctrl</kbd> + <kbd>Enter</kbd> plays the following one. You can also type right in the picture: click the subtitle, then click it again.
- **Split** shows scissors between the words, click where the next subtitle should start. The button on the edge between two subtitles merges them.
- **Word timing:** the words of the selected subtitle sit above the timeline. Drag one and you hear what is said there, hold <kbd>Shift</kbd> for fine steps. Or go to the right spot and press <kbd>H</kbd>. During playback, press <kbd>H</kbd> once for every word.
- **Replace** corrects a word in all subtitles at once.
- With the AI installed, **Improve with AI** decides whether it checks unclear words. **AI text** below the list does it afterwards, for all subtitles or only the selected ones, and also brings back the text without AI. What you rewrote yourself stays.
- **Language:** GPU2Pass recognises the common ones by itself. Pick Turkish, Russian, Ukrainian, Czech, Hungarian, Romanian or a Nordic language by hand, it then asks for a second download (37 MB for Turkish, 584 MB for the others).
- **Several languages in one video:** choose **Several languages** and tap the ones that occur, for example German, English and Turkish. Every sentence is written in its own language. It works best when a sentence ends before the language changes. To make it the default everywhere, set it under **AI → Speech recognition**.
- The buttons above the list change the name and colour of a speaker or merge two. If a line belongs to someone else, click it and change the speaker on its card.
- Dotted words under **Write down what is said…** were not clear. Click one, correct it and press <kbd>Enter</kbd>. Names and game terms go under **AI → Speech recognition → Your own words**. If the AI is installed, it has already checked unclear words: a star marks what it changed, **Bring back the first text** undoes it.
- A microphone on its own track is always recognised as you. Similar voices can be mixed up.

**Style subtitles:** click one and choose **Choose a ready-made look…** on the right, or set glow, outline, shadow, box, motion and position yourself. At the top you decide whether that applies to all or only the selected ones. **Save look…** keeps yours for every project.

**Two people at once:** in **Automatic subtitles…** you choose whether both are stacked, each gets their own place or they follow one another. For a second language, load another subtitle file and add it to the existing ones.

**Edit by text** next to it lists everything that is said. Select words and press <kbd>Del</kbd> to cut them out of the film. **Ums and pauses…** tidies the whole film.

**YouTube – best quality** makes large files on purpose. For small ones choose **Small and good – AV1**.

## Audio and formats

**Audio workshop:** mark a part of the waveform, then <kbd>Del</kbd> removes it, <kbd>K</kbd> keeps only that part and <kbd>M</kbd> mutes it. Loudness, noise, tone and silence are on the right. Save it as an audio file or put it back into the video.

**Converter:** drop files, pick the target format. The list shows for every file what is copied without loss and what has to be re-encoded.

## Tools

Pick a tile, drop a file, choose the settings and start. Your originals stay unchanged.

| You want to | Use |
|---|---|
| rescue a recording that stopped early | **Repair a video** |
| remove the location and device before sharing | **Title and private details** |
| add or shift subtitles | **Subtitles** |
| fix sound that is out of sync | **Swap or shift the audio track** |
| stay below an upload limit without re-encoding | **Split into parts** |
| post a landscape video as a Short | **Vertical with a blurred border** |

An MP4 file whose index was never written can't be rescued. The app tells you so.

Other helpers find stutter, edit chapters, change the container without quality loss, make a GIF with a size limit and turn 360-degree footage into a normal picture.

## Test bench

- **Which quality is enough for me?** shrinks a short part at several levels. Press **Compare** to look closer and **Apply** to use a level.
- **Can I see the difference?** is a blind test. It shows original and result without labels and tells you honestly whether your answers could be luck.
- **How fast is my graphics card?** measures your card with a generated video. The numbers are lower than with long real videos because every short run includes the start.

## Record

1. Choose the screen, a window or a region, and which sound to record. PC sound and microphone go to separate tracks.
2. Press **Record**. **Marker** sets a chapter mark, **Pause** interrupts.
3. The file is saved in `Videos\GPU2Pass` unless you pick another folder. From the list you can send it straight to Shrink, Editor, Audio or Highlights.

The **replay buffer** keeps the last 15 seconds to 10 minutes on your drive until you press **Save replay**. System-wide keys are off by default. Switch them on under **In-game keys** to control recordings from inside a game.

While you record, a running queue pauses and continues afterwards. HDR screens are recorded as normal pictures.

## Library

Add folders with **Add folder**. Double-click plays a video, <kbd>1</kbd> to <kbd>5</kbd> gives stars, <kbd>F2</kbd> renames, <kbd>Ctrl</kbd> + <kbd>Z</kbd> undoes the last file action. **Tidy up** on the left finds the largest files, duplicates and broken videos. Deleted files go to the recycle bin.

All of this is also there when you open a file elsewhere in GPU2Pass: double-click a preview, or select several with the tick or <kbd>Ctrl</kbd>. **From this PC …** opens the Windows dialog.

- **Search by content:** type what happened or what was said, for example *win* or *behind you*. The matching sentence appears below the picture, and a click plays from there. The AI has to watch the clips once first: select them, right-click, **Let the AI watch**. Speech is found once you have used **Write down what is said…**.
- **⋯ → AI in the library …** lets the AI look at new clips while nobody is using the PC. It is off until you switch it on.
- **On this day** at the top shows clips from a week, a month or a year ago, if there are any.
- <kbd>U</kbd> plays a random clip, preferably a good one you haven't watched in a while.
- **Play all** plays everything you see in a row, <kbd>S</kbd> shuffles.
- **Recap** on the left sums up a month or a year and can hand the best clips to Highlights or the editor. Stars improve the selection.

## Highlights

1. Drag in a recording. It plays right away, <kbd>F</kbd> shows it in full screen.
2. Press **Analyse** on the right and go through the moments: <kbd>J</kbd> keeps, <kbd>N</kbd> discards. The slider decides how many are shown.
3. **Preview first** plays everything that will be saved. Then save the moments as separate files, as one file or as chapters, or open them in the editor.

**By hand:** go to the spot, <kbd>I</kbd> sets the start and <kbd>O</kbd> the end. Drag the edges of a moment to adjust it. You can still analyse or use the AI at any time, your moments stay.

Under **Custom search** you teach GPU2Pass a sound or a sign on the screen, for example a victory message. It then finds it in other recordings too. Expect some false hits, so look through the list before you save.

**Watch with AI (optional):** A small AI model on your own PC describes your clips and puts the best ones first.

1. Press **Install AI** in Highlights or under **AI**. It downloads 3.4 GB once. You can cancel and carry on later, and remove it again under **AI → AI model**.
2. Type what you are looking for, for example *only wins*, or leave the field empty.
3. Press **Watch all**. Every clip gets a title, a sentence and a score, and you can search the descriptions.

It needs an NVIDIA card with about 5 GB of free video memory, so close games first. It reads large on-screen text well and guesses more often with everything else. A loud reaction on a separate microphone track moves a clip up.

**What happens in the video** shows a summary and the events step by step. Click a line to jump there. With speech recognition installed, **Listen as well** adds what was said.

## The AI on your PC

Everything about it is under **AI** in the bar on the left, or press <kbd>Ctrl</kbd> + <kbd>I</kbd>. It needs an NVIDIA card. Nothing leaves your PC.

- **Chat:** ask about your clips or press **+ Clip** to talk about one. If you name a time such as *0:20*, it looks exactly there. **Thinking** decides whether it thinks first, and you can read along. It only talks and cannot change anything on your PC.
- **Names for clips:** in the library, select clips, right-click, **Let the AI name them …**. You see every name first and can ask for another suggestion. For one file, <kbd>F2</kbd> and **Name from the AI**. <kbd>Ctrl</kbd> + <kbd>Z</kbd> undoes it.
- **Your AI:** your own rules, styles, what matters to you, and settings for a single game. Enter yourself and your friends under **People**, then they appear in names. **Automatic** lets it work while nobody is using the PC.
- **AI model:** larger models understand more and take longer. Each one says whether it fits your PC. Models from LM Studio or a folder of yours work too. If your card and driver can run the **Speed pack**, it is recommended here.
- **How it got there …:** next to a clip in the library, shows what the AI saw, heard and made of it.

If something else needs the graphics card, for example your queue or a recording, the AI makes room.

## AI control

Claude, Codex, Antigravity, Gemini CLI, LM Studio, Cursor and other apps that support MCP can operate GPU2Pass for you.

1. Open **AI → AI control** and press **Connect** next to your app. For other apps, copy the entry shown there.
2. Restart that app once.
3. Ask in the chat, for example: *Make yesterday's clips smaller than 50 MB.*

By default, GPU2Pass asks you in its own window before it deletes, replaces or overwrites anything. The connected app sees file names and details of your videos. When it looks into a video, single pictures go to its provider, unless the AI runs on your PC.

## Settings and updates

The cog at the bottom left, or <kbd>Ctrl</kbd> + <kbd>,</kbd>, opens everything that applies to the whole app: language, colours, queue, working hours, notifications and updates. Settings for a video stay on the right in Shrink.

**Updates:** GPU2Pass asks GitHub for a new version once a day at most, downloads it, compares the checksum and installs it when you close the app. Your settings, queue and profiles stay. Under **Settings → Updates and about** you can update right away, be told only, or switch the automatic check off.

This works from 5.2.0 on. If you have an older version, run the new installer once by hand.

## Shortcuts

<kbd>F1</kbd> shows all shortcuts in the app, <kbd>Ctrl</kbd> + <kbd>K</kbd> finds every action and setting.

| Key | Action |
|---|---|
| <kbd>Space</kbd> | play or pause |
| <kbd>←</kbd> <kbd>→</kbd> | one frame back or forward, with <kbd>Shift</kbd> one second |
| <kbd>I</kbd> / <kbd>O</kbd> | section starts or ends here |
| <kbd>S</kbd> | split |
| <kbd>C</kbd> | crop, rotate, mirror |
| <kbd>F</kbd> | full screen |
| <kbd>L</kbd> | repeat the section |
| <kbd>M</kbd>, <kbd>+</kbd> / <kbd>-</kbd> | sound on or off, louder or quieter |
| <kbd>P</kbd> | preview encode from the playhead |
| <kbd>V</kbd> | compare with the original |
| <kbd>F2</kbd> | rename the file |
| <kbd>Ctrl</kbd> + <kbd>Z</kbd> / <kbd>Y</kbd> | undo or redo |
| <kbd>Ctrl</kbd> + <kbd>1</kbd> to <kbd>9</kbd> | switch workspace, <kbd>0</kbd> opens the start page |
| <kbd>Ctrl</kbd> + <kbd>,</kbd> | settings |
| <kbd>Ctrl</kbd> + <kbd>C</kbd> | copy the finished file, ready to paste |
| <kbd>Ctrl</kbd> + <kbd>M</kbd> | small window |
| <kbd>Ctrl</kbd> + <kbd>H</kbd> | history |
