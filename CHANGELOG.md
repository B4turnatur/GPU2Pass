# Changelog

All public versions of GPU2Pass. Downloads and checksums are on the [release page](https://github.com/B4turnatur/GPU2Pass/releases).

## [7.5.0] – 2026-12-31

### Added
- **Several languages in one video.** Do you switch between German, Turkish and English while you play? Choose **Several languages** under **Spoken language** and tap the ones that occur. Every sentence is written in its own language, in the text and in automatic subtitles. In our test with mixed clips, 16 to 19 out of 100 words were wrong. Before, it was 46 to 48, because Turkish was missing completely
- **Measure quality with CVVDP.** A third choice next to VMAF and SSIMULACRA 2, developed at the University of Cambridge. It also looks at colour and flicker and works with HDR videos. You find it in the advanced settings of Smart 2-Pass, it needs Turbo. VMAF remains the default
- **Nicer calm scenes.** A new switch in Smart 2-Pass: calm pictures look better, fast motion gets a little less, and the file stays about the same size. It is off by default. In our blind tests it did not help with every video, so try it on your own clips

### Changed
- **Turkish is understood better,** especially with game sound: 20 instead of 28 out of 100 words were wrong in our test. The download for it is only 37 MB, before it was 584 MB. If you already have the old one, GPU2Pass asks once whether you want to switch

### Fixed
- Turkish subtitles in styles with capital letters, such as Shorts, now use the right letters (İ instead of I)

## [7.4.0] – 2026-12-29

### Added
- **Files and folders work the same everywhere.** Shrink, Target size, the editor, Watch and the library now share the same folders, right-click menus and keys. Whatever you can do with a file or folder in one place, you can do in the others
- **Folders with subfolders in Target size and the editor.** Expand and collapse them, search, sort, and filter by open, finished or failed
- **Drag files onto a folder** to move them, hold Ctrl to copy. Ctrl+Z brings moved and deleted files back
- **More in the right-click menu of a folder:** watch it, add it to the library, rename or move it, create a subfolder, paste files, sign everything inside
- A search box in Watch, and a help article about files and folders

### Changed
- **Signing is instant.** GPU2Pass no longer rewrites the video, picture and sound stay untouched. In our test with a 563 MB recording on a NAS, it took half a second instead of 30. Several videos are signed at the same time
- **Remove signature** now leaves such a video exactly as it was before you signed it
- If the power or the network fails while a video is being signed, GPU2Pass puts the file right by itself the next time it starts

### Fixed
- NVIDIA recordings could not be signed. GPU2Pass copied them completely first and then refused
- After a restart, videos in Target size could keep showing "ffmpeg hasn't been found yet"
- A moved or renamed file now appears in its new folder right away

## [7.3.0] – 2026-12-29

### Added
- **Subfolders in Watch.** Expand a watched folder and see for every subfolder how much is done and how much is still open. Click one to see only its videos. You can exclude single subfolders, videos in them are not touched
- **Sign videos yourself.** In the library, mark single videos, a folder or everything as done with **Sign …**, also with a right-click in Watch. If a video is not demonstrably from GPU2Pass, it gets its own badge, **By hand**, which you can remove again. Picture and sound stay exactly the same
- **Measure quality with VMAF or SSIMULACRA 2.** VMAF remains the default. SSIMULACRA 2 is stricter: fast games come out about twice as big at its default target. You find it in Smart 2-Pass under the more advanced settings. It needs Turbo, HDR videos are still measured with VMAF

### Changed
- **Ready much faster after a restart, especially on a network drive.** Shrink and Watch now only read new and changed videos. In our test with 200 videos on a NAS, that took 0.4 instead of 11 seconds. If you close GPU2Pass halfway through, it carries on from there. After the update, your videos are read once more
- **The library goes through large folders almost three times as fast.** In our test on a NAS with thousands of videos and folders, it took 9 instead of 25 seconds

### Fixed
- If another program, such as a virus scanner, held on to the finished file, the video could end up without a signature and later count as not done. Sometimes the result was even lost. GPU2Pass now waits and tells you if something is missing. Affected videos are recognized

## [7.2.2] – 2026-12-29

### Changed
- **The speed display shows the current speed.** It used to show the average since the start of the video, so on long videos the number kept climbing for minutes. Now it shows the last ten seconds, and you see right away when something really slows down. The speed curve under System load follows it

## [7.2.1] – 2026-12-29

### Fixed
- **Long lists no longer slow down.** In 7.2.0, a little graphics memory stayed in use after every video. After a few dozen videos the card could be full, and everything became several times slower
- If you start a game in the middle of a long list, GPU2Pass adapts to the remaining graphics memory within a few minutes. 7.2.0 only checked at the beginning

## [7.2.0] – 2026-12-29

### Added
- **Short videos start before you do.** GPU2Pass begins with videos of up to five minutes as soon as they are in the list. When you click **Start**, they are often already done. Your originals are not touched before that. GPU2Pass waits while a game runs in full screen and on battery power. You can turn this off in Settings, Queue, **Work ahead**
- A help article about it, and a clearer description of the **Archive** profile: only about half the loss of the default, almost as fast, and files about 1.7 times as big

### Changed
- **Lists of short clips finish two to three times as fast.** Twelve clips of 5 seconds now take 6.4 instead of 20.4 seconds, nine clips of 15 seconds take 12.0 instead of 25.7 (1440p60 to AV1, RTX 5070 Ti). Size and quality stay practically the same
- **Single short videos take about a fifth less time.** Long 1440p videos take about as long as before
- **More even quality.** The weakest second of a video now looks better in most of our tests. Added up, files stay as small as before, a single short clip can come out a few percent smaller or larger

## [7.1.0] – 2026-12-28

### Added
- **Watch, a workspace for watched folders.** For every folder you choose Smart 2-Pass, a target size or a profile, which videos count, where the result goes and what happens to the original. Recordings that arrived while GPU2Pass was closed are picked up at the next start.
- **See what is in a watched folder.** All its videos as pictures, with what is done and what is still open. Play them, compare them, or select several and process them. **Check folder** shows what GPU2Pass has already shrunk.
- **Target size for many videos at once.** Add videos and whole folders to a list, also straight from the library. You see beforehand whether each one fits and how it will look. Use one size for all, or give single videos their own.
- **Replace all originals with one button**, in Shrink, Target size and Watch, or only the ones you selected. You first see every video with its old and new size. Anything that doesn't match, such as a cut-out part, is not ticked.

### Changed
- Watched folders moved from the settings to the new workspace. Your folders are taken over
- A watched folder can now move originals to another folder or delete them right away. Deleting has to be switched on for each folder and comes with a clear warning

### Fixed
- Watched folders missed videos that arrived while GPU2Pass was closed
- Watched folders ignored the minimum size, and their own target folder had no effect when originals were replaced
- Clip names from the AI could miss the names of other players when the PC was busy

## [7.0.1] – 2026-12-27

### Fixed
- **Target size and Share could not compare some videos.** The side-by-side pictures were missing, and the result could look worse than necessary. In our test this happened with 3 of 7 clips, now with none
- Target size: one tab had the wrong name in English

## [7.0.0] – 2026-12-27

### Added
- **Target size.** A new workspace for one job: make a video fit a limit, for example 10 MB. You see original and result side by side before you start, with a magnifier and in motion. Leave everything automatic, or set the format, resolution, frame rate (up to 120 fps), picture, sound and file name yourself.
- Links to the new website, [gpu2pass.com](https://www.gpu2pass.com), and a button to buy me a coffee. GPU2Pass stays free, and nothing is locked behind a donation

### Changed
- **Videos with a size limit look much better.** Four test films kept below 10 MB now reach 89 instead of 78 out of 100 on average (VMAF, RTX 5070 Ti). It takes a little longer, 27 instead of 18 seconds for all four. **Share** for Discord and WhatsApp gets the same improvement.
- AV1 with Turbo is now saved in 10 bit: about 3 percent smaller at the same quality in twelve test clips, and almost as fast. If you prefer 8 bit, set **10 bit** to **Off** under **Fine-tuning**
- Smart 2-Pass, Target size and Editor are now the big three on the start page and at the top of the sidebar. Audio moved next to Record
- **File size** is no longer a target in Shrink, Target size replaces it. Your saved settings and profiles keep working

### Fixed
- Videos shrunk to a lower resolution could look a little soft
- Files with a size limit could end up slightly larger than allowed
- Share: phone videos that were already small enough still contained the place where they were recorded

## [6.8.2] – 2026-12-27

### Changed
- **Films with titles and subtitles export twice as fast with Turbo.** 20 seconds of 1440p60 with animated subtitles now take 3.5 instead of 7.4 seconds, 2.5 minutes take 19 instead of 41 (RTX 5070 Ti). They look the same.
- Recordings with slightly uneven timing play a little smoother in these films

### Fixed
- Editor: videos with an odd width or height, for example 853×480, could not be exported in 6.8.1
- Editor: an animated title with changed colours stopped the export
- Editor: in rare cases a single frame was off by one
- Editor: more accurate colours for 4:4:4 and 4:2:2 recordings

## [6.8.1] – 2026-12-27

### Changed
- **Exporting from the editor is much faster.** If your film only has cuts and you export it with Turbo, 20 seconds of 1440p60 now take 4 instead of 14 seconds (RTX 5070 Ti). The quality stays the same, the file gets 1 to 6 percent larger.
- Exports with titles, transitions, colours or effects take about 20 to 55 percent less time in 1440p. Small videos gain less

### Fixed
- Editor: with blur, the edges of the picture came out slightly wrong

## [6.8.0] – 2026-12-26

### Added
- **Subtitles are much easier to edit.** Every subtitle is a card: click it to correct, split or merge it. You can also type right in the picture: click a subtitle, then click it again.
- **Put every word at the right moment.** The words of the selected subtitle sit above the timeline. Drag one and listen while you do, or press <kbd>H</kbd> when it is spoken, also during playback.
- **Watch a recording before you cut it.** In Highlights the video plays right away, in full screen (<kbd>F</kbd>) and up to four times as fast. **Preview first** shows you the result before you save.

### Changed
- Bigger buttons and text and more space in the whole app, same colours. The installer has the same look now
- Highlights: dragging in the timeline only scrubs and no longer creates moments. <kbd>I</kbd> sets the start, <kbd>O</kbd> the end, and you can still drag the edges of a moment

### Fixed
- Highlights: the start or end was sometimes off if you pressed <kbd>I</kbd> or <kbd>O</kbd> right after a click
- Editor: in small windows some buttons below the preview were cut off, for example the one for sound
- The installer showed too little disk space. GPU2Pass needs about 155 MB

## [6.7.0] – 2026-12-26

### Added
- **Better speech recognition.** In our test with voices over game sound, wrong words went down from 10.5 to 7.3 percent, and subtitles match the spoken word more closely. The download is now 543 MB. If you already have speech recognition, GPU2Pass asks once whether to get the new one, and the old one keeps working until then.
- **Better at telling who is speaking.** GPU2Pass counts the voices itself. In our test, 89 instead of 78 percent of the sentences were given to the right person, with four people 88 instead of 64. It needs 107 MB on top of speech recognition, before it was 63.
- **Subtitles with or without AI.** Switch **Improve with AI** on or off in **Automatic subtitles…**. Afterwards, **AI text…** improves all subtitles or only the selected ones, or brings back the text without AI. Whatever you rewrote yourself stays.
- **Pick highlights by hand.** **Pick them yourself** opens a recording right away, without analysing and without AI. <kbd>I</kbd> sets the start, <kbd>O</kbd> the end. Analysing and AI are separate steps now, and you can still use them later.

### Changed
- Some languages, such as Turkish, Russian, Ukrainian, Czech, Hungarian, Romanian and the Nordic ones, have to be chosen by hand and need a second download (584 MB). That one works as before
- On new installations, shrunk videos keep the date of the original. If you already use GPU2Pass, your setting stays as it is

### Fixed
- Editor: the playback bar was sometimes greyed out and could not be clicked
- Subtitles: when two people talked at once on separate audio tracks, their words were jumbled
- Highlights: the panel on the right stayed empty if the AI was installed and no recording was selected

## [6.6.0] – 2026-12-26

### Added
- **Turbo takes almost any video.** AVI with DivX or Xvid, WMV, DVD files, DV, MPG, FLV, ProRes, GIF, old phone videos and much more. In our test, 105 of 105 different files worked, before it was about half. The quality and speed for all the files that already worked are unchanged.
- **Up to 8K** instead of 4K, and very small videos too.
- **Old recordings without stripes.** Footage from camcorder, DVD and TV becomes smooth full pictures.
- **Any file name.** GPU2Pass knows 53 instead of 17 file extensions. If a file has an unknown extension or none, drag it in on its own and GPU2Pass recognizes it.

### Fixed
- **Many AVI files with DivX or Xvid lost frames** when they were made smaller with Smart 2-Pass or Turbo, and the video stuttered. GPU2Pass did not notice this. If you shrank such files with an older version, play the results and shrink them again while you still have the originals. The same happened with bare MPEG-2 files (`.m2v`)
- Black-and-white H.264 videos came out as garbage in some cases
- If a file is too damaged to read, GPU2Pass now says so and leaves it alone
- Sound that doesn't fit into an MKV file is converted instead of stopping the job

Transparency is lost, none of the output formats supports it.

## [6.5.0] – 2026-12-25

### Added
- **A place of its own for the AI.** Click **AI** in the bar on the left or press <kbd>Ctrl</kbd> + <kbd>I</kbd>. You see what it has watched, your newest clips and what it says about them, and all its settings.
- **Chat with the AI on your PC.** Ask about your clips, get ideas for titles, or attach a clip and ask what happens at 0:20. You can watch it think, or tell it to answer right away. Nothing you write leaves your PC.
- **Clips with proper names.** The AI listens and watches, then suggests a name: the best line word for word, what happened, and which of your friends were there. You see every name before anything is renamed, and undo works. A single file goes with <kbd>F2</kbd>, and if you like it names new clips by itself while nobody is using the PC.
- **Your AI, your rules.** Write down what it should always keep in mind, pick one of six styles or your own, and decide what matters to you. It can be different for every game, and you can add your own events for it to look for. Try everything on a real clip before you decide.
- **Choose the model.** Take a larger one if your graphics card has room for it, or use a model you already have, for example from LM Studio.
- **Speed pack.** An optional download (656 MB) that makes the AI faster. On an RTX 5070 Ti, watching a 45-second clip took 12 instead of 17 seconds, and 40 instead of 81 with a large model. GPU2Pass recommends it if your card and driver can run it (GTX 16, RTX 20 or newer).
- **How the AI got there.** For every clip you can read what the AI saw and heard, what it made of it and which titles it rejected.

### Changed
- **Transcripts and automatic subtitles get more words right** if the AI is installed: it checks unclear words. In our test with voices over game sound, wrong words went down from 9.9 to 9.0 percent, and in one clip at normal volume from 7 to 3. A star marks every change, and one click brings back the first text. What you correct by hand stays
- Descriptions now also tell you what people were talking about. **Describe again** updates older clips
- The settings for the AI, speech recognition and AI control have moved from **Settings** to **AI**

Everything the AI does is optional and runs on your PC. It needs an NVIDIA card and can be wrong, especially the small model.

## [6.1.0] – 2026-12-25

### Added
- **Turbo in the editor.** Films now export with Turbo: a small file, at the quality you choose. The measured quality is shown when it is done.
- **Choose straight from the library.** Wherever you open a video, music or an image, you now see your recordings with previews, search and filters. **From this PC …** still opens the Windows dialog.
- **Subtitles that glow and move.** Eleven more ready-made looks from calm to gaming, with glow, hopping, waves, blur and more, also just for the spoken word. Spacing, shadow, box and position can all be changed, with room left for TikTok, Shorts and Reels. Save your own look and use it in every project.
- **Everyone on screen at once.** When two people talk at the same time, both subtitles are shown, stacked or each in their own place. A second language works too.
- **You and your friends, separately.** If a recording has its own microphone track, both sides appear in the text, even when you talk over each other.
- **Your own words.** Add names and game terms so they are understood more often. Words GPU2Pass was not sure about are dotted: click, correct, done.

### Changed
- **Turbo is now the standard** in every profile with a target quality, including YouTube, vertical and sharing. New installations start with target 93. Your own profiles and settings stay as they are
- Subtitles match the spoken word more closely
- Writing down speech is several times as fast with an NVIDIA card, if the AI for Highlights is installed. Without it, everything works as before
- The AI for Highlights took about a third less time in our test on an RTX 5070 Ti, reads on-screen messages more reliably and invents fewer fights and defeats
- 1000 videos that the library already knows are in the queue in under a second instead of eight. New folders are read two to three times as fast
- Previews in the library and the queue are ready before you scroll to them

### Fixed
- Files dropped in right after the start could go missing
- Editor: the last automatic subtitle could reach past the end of the film and leave a black picture there
- Editor: joining shortened subtitles could mix up the timing of their words
- Highlights: a search for only wins also showed other moments
- Some videos had no preview picture

Exporting with Turbo needs some free disk space for a while: about 5 GB for eleven minutes in 1080p in our test.

## [6.0.0] – 2026-12-24

### Added
- **Automatic subtitles.** GPU2Pass writes down what is said and puts finished subtitles on your film. Five looks, also word by word as in short videos: the spoken word lights up, sits in a box or stands alone.
- **Every voice in its own colour.** Say how many people are talking and the subtitles show who is speaking. Names and colours can be changed, and lines can be moved to someone else.
- **Fix anything by hand.** Split and merge subtitles, replace misheard names everywhere at once and drag each word to the right moment.
- **Edit by text.** Read what was said, select a sentence, press <kbd>Del</kbd>, and it is gone from the film. Ums and long pauses can go all at once.
- **Write down what is said** in any video, search it, copy it or save it as SRT, VTT or text.
- **Find clips by their content.** The library search now also finds what happened and what was said. One click plays from exactly there. New: titles and points from the AI, **Best first** and filters such as wins.
- **New clips are watched while you are away.** If you switch it on, the AI looks at new clips when nobody is using the PC, and stops as soon as you are back.
- **What happens in the video.** Highlights shows a summary and the events step by step, together with what was said. Click a line to jump there.

Speech recognition is optional and not part of the installer: one click downloads it (584 MB, plus 63 MB for telling voices apart), one click removes it. It runs only on your PC and needs no graphics card. It mishears more often with loud game sound, shouting or several people at once.

### Changed
- The AI for Highlights is better at telling whether you won, were out or were just spectating
- After cancelling, the AI continues where it stopped
- Subtitles stay with the right word when you cut, shorten or change the speed
- Vertical export can follow the action
- Move your recordings folder in GPU2Pass and new recordings go to the new place

### Fixed
- Editor: colours and fonts in the preview now match the finished film more closely
- Editor: trimming two linked clips could shorten them twice
- Library: a search for a win also found defeats in German, and impossible dates in file names were sorted wrongly
- Older AI descriptions could disappear with large collections

## [5.6.1] – 2026-12-24

### Changed
- **Everything closes the same way.** Every window now closes with its button, with <kbd>Esc</kbd> or with a click next to it. If you have typed something or it is still working, a click next to it keeps it open.

### Fixed
- Messages with a button, such as the one after an update, stayed for a minute and could not be closed
- In small windows, the timeline covered the **Done** button while cropping
- <kbd>Esc</kbd> closed the log only in Shrink, and the guided tour only after a click into it
- **Report error** in the diagnostic report and **Open form** in the test bench did nothing
- Audio: the box with the saved file can be closed, and naming a preset or look can be cancelled with a button
- The filter bar of the queue stayed open after <kbd>Esc</kbd>

## [5.6.0] – 2026-12-24

### Added
- **Share in two clicks.** Right-click a video, **Share …**, then <kbd>Ctrl</kbd> + <kbd>V</kbd> in Discord or WhatsApp. GPU2Pass makes the clip fit the size limit, tells you beforehand how it will look and puts it on the clipboard. It is also in Windows Explorer, in Record, the library, Highlights and the editor. Nothing is uploaded, your original stays.
- **Share from inside a game.** One key saves the replay, makes it small and puts it on the clipboard. If you already had the in-game keys switched on, assign this one yourself under Record.
- **Rediscover old clips.** The library shows clips from this day a week, a month or a year ago. <kbd>U</kbd> surprises you with a random one, **Play all** plays a folder, collection or search in a row, and **Recap** looks back on a month or year.
- **Emphasise a moment in the editor.** Zoom, slow motion, freeze frame, shake or black and white with a matching sound, in two clicks. Plus 20 sound effects, colour emojis and a zoom to the beat of your music.
- **A summary when the queue is done**, with before, after and the biggest saving, and milestones for the total space you saved.
- **More for folders and files.** Paste videos from Windows Explorer with <kbd>Ctrl</kbd> + <kbd>V</kbd>, rename or move whole folders, even to another drive, and rename several files at once with <kbd>F2</kbd>. All with undo.
- Tips on the start page, which you can switch off
- AI control can get a clip ready to send

### Fixed
- After renaming or moving a recording, its Highlights results and AI descriptions were gone. They now stay with it, and Audio and Tools follow the new name too.
- Editor: beat markers drifted away from the music when a freeze frame or slow motion was added before them
- Library: the setting to play the next video afterwards was not remembered
- Messages could stop appearing after renaming files in the library
- A few hints in text fields stayed German in the English version

## [5.5.0] – 2026-12-24

### Added
- **Folders in the queue.** Drop in a folder and it stays a folder, with subfolders you can fold. Open it with a double-click, sort by columns in the new large list, and move, copy or rename files or put them in the recycle bin, all with undo. <kbd>Del</kbd> still only takes a file off the list.
- **GPU2Pass recognises its own videos.** Finished videos carry a small signature with date, quality and the size before. They get a badge, even after renaming or on another PC, and are left out when you add a whole folder. It holds no names or paths and can be switched off under Output. Older videos can be signed afterwards without encoding them again.
- **Watch with AI in Highlights (optional).** A small AI model on your own PC describes your clips and puts the best ones first. It is not part of the installer: one click downloads it (3.4 GB), one click removes it. Needs an NVIDIA card with about 5 GB of free video memory. Your videos never leave your PC. It can be wrong, so guesses are marked.
- **Loud reactions count.** If you get loud on the microphone, the clip moves up when the AI watches it. This needs the microphone on its own audio track.
- **AI control.** Claude, Codex, Antigravity, Gemini CLI, LM Studio, Cursor and other apps that support MCP can operate GPU2Pass from the chat. It is off until you switch it on under Settings → AI control. By default, GPU2Pass asks you in its window before it deletes or replaces anything.

### Fixed
- Highlights: shouts could be missed when noise suppression makes the pauses completely silent

## [5.4.0] – 2026-12-24

### Added
- **Rename videos with <kbd>F2</kbd>** in Shrink, the editor and Record, not only in the library. The file itself gets the new name, so it also shows in Explorer. In Shrink and the editor, subtitles with the same name come along and there is an undo button. Cuts and settings stay, and existing files are never overwritten.

### Fixed
- Library: after renaming a video that was also in the queue or in the open editor project, the preview, history and project could still look for the old name

## [5.3.1] – 2026-12-24

### Changed
- Updated licence texts and source package. The app itself works exactly as before.

## [5.3.0] – 2026-12-24

A friendlier interface. Everything you know is still there.

### Changed
- **Softer look in every workspace.** Rounder switches and sliders, clearly separated sections and custom drop-down lists. The colours are the same.
- **Shrink:** jobs are in two columns, "Also applies" is at the end of the panel, and notches on the quality slider show where the next level begins
- **Start page:** eight cards you can click or drop videos onto
- **Editor:** the export window is split into clear sections, tabs have icons, and the keyframe button is to the right of the value
- **Library:** a separate button for the sort direction, active filters shown as tags, picture size at the top
- **Record:** source and purpose are picked with large buttons, folded sections show their current value

### Fixed
- **Thoroughness** and **Thorough lookahead** could stay hidden in Simple encode after using Smart 2-Pass with Turbo
- Editor and audio workshop: the timeline or waveform could be drawn at the wrong size when the display scaling changed while the app was open

## [5.2.1] – 2026-12-24

### Fixed
- Editor: the preview could turn black for a moment when playback reached a clip with very few keyframes, mostly in MKV files. Clips are now loaded earlier. If one still isn't ready, you see a small picture of the right spot instead.
- After switching the language, one line below the bitrate graph stayed in the old language

## [5.2.0] – 2026-12-24

GPU2Pass now updates itself, and every workspace is easier to read.

### Added
- **Updates inside the app.** GPU2Pass looks for a new version once a day at most, checks the download against the checksum on GitHub and installs it when you close the app. You can also update right away or switch it off.
- **Settings** have a workspace of their own with eight pages and a search: cog at the bottom left or <kbd>Ctrl</kbd> + <kbd>,</kbd>
- **Highlights** can analyse all recordings in one go, and every recording in the list has a shortcut there

### Changed
- **Shrink:** the panel on the right only shows what belongs to the video. The quality is shown in words, "Also applies" sums up picture, audio and output, and rarely used settings are folded away.
- **Editor:** labelled buttons above the timeline, properties in tabs, a shorter project menu, first steps in an empty project
- **Audio & Format:** all five parts share the same layout
- **Record** and **Highlights:** the essentials first, everything else folded away with its current value in the heading
- **Library, Tools, Test bench, System load:** tools sorted by task, plain questions instead of technical names, and a clear answer to "What is slowing things down?"
- If installing over an older version fails halfway, all old files come back

### Fixed
- Editor: **Place all** in the empty timeline didn't react to the mouse
- Search with <kbd>Ctrl</kbd> + <kbd>K</kbd> said settings were hidden when it was opened from another workspace
- Highlights: the curve could stay zoomed in to one second

## [5.1.0] – 2026-12-24

### Added
- Volume slider in the preview and the comparison, the setting is kept
- Full screen for both with <kbd>F</kbd>, <kbd>F11</kbd> or a double-click. The controls hide while the video plays.
- Repeat the selected section in the preview, or four seconds around a spot in the comparison
- Comparison: slow motion down to 0.25×, sound of the original or the result, and <kbd>X</kbd> to switch between showing only the original and only the result

### Fixed
- Turbo stopped with "The process cannot access the file" (os error 32) when another program, for example a virus scanner or cloud sync, briefly held a temporary file. It now waits until the file is free.

## [5.0.0] – 2026-12-24

Three new workspaces, a new layout and a faster Turbo.

### Added
- **Record:** screen, window or region in AV1, HEVC or H.264. PC sound and microphone as separate tracks, replay buffer up to ten minutes, system-wide keys, markers, schedule, automatic splitting, camera picture.
- **Library:** all videos with previews, search, stars and collections. Finds large files, duplicates and broken videos, renames and sorts with preview and undo.
- **Highlights:** finds loud and lively moments in long recordings, your own sounds and on-screen signs. Builds a film to the beat of your music and cuts out loading screens.
- **Queue:** three questions for a fitting profile, profiles in folders, profiles for TVs, iPhone, Android and Plex, several versions of a file in one go, working hours and automatic breaks, carrying on after a crash, watched folders with their own profile, list of replaced originals with a way back, command line and batch files
- **Editor:** masks, blurring with tracking, speed curves, multicam, more transitions, shapes, arrows and magnifier, word-by-word subtitles, earlier versions of a project
- **Picture:** restore old videos, colour curves, single colours, white balance, straighten fisheye and horizon, save and share looks, before and after with a slider
- **Audio:** split long recordings, join songs to a mix, repair spots, learn noise, audiobooks with chapters, read text aloud
- **Tools and test bench:** 14 new tools, including stutter finder, chapters, GIF with a size limit, change of container without quality loss and 360-degree footage. Blind test with moving video.
- Start page, built-in help with search, black theme, high contrast, your own colour and larger text

### Changed
- The workspaces are now in a bar on the left. You can sort and hide them.
- **Less waiting at the end:** about 2 instead of 14 seconds in our test with a 14 GB video
- **Reading a video at the start** took 0.03 instead of 9 seconds for a 14 GB MP4, and about 1 instead of 10 seconds for MKV on an SSD.
- **Faster Turbo:** whole exports ran up to 15% faster in our tests, depending on length and format, at the same size and quality.
- Turbo never switches to Smart on its own any more. If it can't process a file, it says why and leaves the file unchanged.

### Fixed
- *Repair a video* could mix up the order of frames in files with B-frames
- MPEG-4 video with B-frames was decoded wrongly on the graphics card
- The comparison could show the original one frame off

## [4.5.0] – 2026-12-23

The biggest update so far, with two new workspaces.

### Added
- **Tools:** 15 helpers for single files. Repair a video, find dropouts, compare two videos, checksums, file details in plain words, remove private details, subtitles, swap or shift audio, arrange tracks, pictures from a video and back, several videos in one picture, vertical with a blurred border, loop and boomerang, split into parts.
- **Test bench:** see the same part of a video at several quality levels with estimated sizes, take a blind test, or test your graphics card and copy the result for a report
- **Queue:** rules for new files, file names from a pattern, statistics, find duplicate videos, save and load the queue, filter and group, start at a set time, keep only the start or end, copy or drag out results, overview picture, small window, custom shortcuts, put the PC to sleep when done
- **Editor:** subtitles, title templates and animations, slow zoom and pan, freeze frame, change the speed of a marked range, quieter music during speech, markers on the beat, vertical version, adjustment layer, project templates, export several versions in a row, cut out silence, split at scenes, chapters for YouTube
- **Audio:** presets, equaliser, de-esser, noise gate, click and hum removal, reverb and echo, stereo tools, loudness for platforms, spectrogram, track mixer, microphone recording, batch processing, tags and cover picture
- Quality report as a single HTML file, bitrate graph as picture or table, system load as a table

### Fixed
- HEVC and H.264 files in MKV reported 62.5 instead of 60 fps, or 125 instead of 120. Only the information in the file was wrong, the pictures were fine.
- File names were partly translated in the English editor

## [4.3.0] – 2026-12-23

### Added
- Rough estimate in the queue whether shrinking a video is worth it, with sorting and skipping
- Diagnostic report for bug reports, without names and paths. Nothing is sent.
- **Again** button for results and errors
- Editor: close gaps, select everything from the playhead, zoom to the selection
- Cover pictures from videos are kept in MP3, M4A and FLAC

### Changed
- When in doubt, the original always stays: after cancelling, when the result can't be checked, when the quality target was missed or when the original was changed in the meantime
- Main window fits screens from 1024×600 and starts maximised when space is tight
- The start screen explains a missing card, an old driver or a card without AV1
- The audio workshop shows its controls only when a file is open
- The system load view needs far less processing power and shows the card GPU2Pass really uses

### Fixed
- Originals could be replaced after cancelling during the final check, or with HEVC and H.264 without Turbo when the quality target was missed
- Folders of your own named like a GPU2Pass working folder could be deleted
- Replacing the original failed when the output folder was on another drive, or right after adding a short clip
- A watched folder that was briefly unreadable was treated as completely new
- "Skip" left out missing sections when some files already existed
- Some AVI videos became far too large with *Simple encode*
- "Remove silence" could cut at the wrong places after switching files
- Cover pictures became a second video track in MKV
- Editor: mono audio was 3 dB too quiet in the export, jumping during playback had no effect, inserting a title could separate picture and sound, and ten more
- The comparison could not be closed with the mouse in narrow windows

## [4.2.0] – 2026-12-23

### Added
- Save the comparison of original and result as a picture
- Crop by numbers, for example exactly 1920×1080
- Export the history as a table for Excel
- Check for a new version, only when you press the button

### Changed
- The app checks what the graphics card can really do. Cards without AV1 use HEVC automatically.
- Turbo adapts to the available video memory
- Clear messages when no suitable card is found or the driver is too old

### Fixed
- Encoding with very long folder paths
- Wrong savings when the speed was changed
- Missing scene values after a restart

## [4.1.2] – 2026-12-23

### Fixed
- Two labels that were still German in the English interface

## [4.1.1] – 2026-12-23

### Changed
- All file and folder names in the installer and the source package are in English

## [4.1.0] – 2026-12-23

First public version.

- Shrinks videos to AV1, HEVC or H.264 and shows the measured quality
- Video editor with several video and audio tracks, titles and transitions
- Audio workshop and format converter
- Live view of graphics card and encoder load
- English and German interface

[7.4.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v7.4.0
[7.3.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v7.3.0
[7.2.2]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v7.2.2
[7.2.1]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v7.2.1
[7.2.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v7.2.0
[7.1.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v7.1.0
[7.0.1]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v7.0.1
[7.0.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v7.0.0
[6.8.2]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v6.8.2
[6.8.1]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v6.8.1
[6.8.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v6.8.0
[6.7.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v6.7.0
[6.6.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v6.6.0
[6.5.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v6.5.0
[6.1.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v6.1.0
[6.0.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v6.0.0
[5.6.1]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v5.6.1
[5.6.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v5.6.0
[5.5.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v5.5.0
[5.4.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v5.4.0
[5.3.1]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v5.3.1
[5.3.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v5.3.0
[5.2.1]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v5.2.1
[5.2.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v5.2.0
[5.1.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v5.1.0
[5.0.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v5.0.0
[4.5.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v4.5.0
[4.3.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v4.3.0
[4.2.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v4.2.0
[4.1.2]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v4.1.2
[4.1.1]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v4.1.1
[4.1.0]: https://github.com/B4turnatur/GPU2Pass/releases/tag/v4.1.0
