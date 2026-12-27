# Audiophile Heaven Music Player

An audiophile music player for Linux, for the music on your own disks, in your own folders. It shows what happens to the sound on its way to your DAC, and says "Bit-perfect" only when it has checked.

![All music: album cards with large covers and their songs in one long list, the genres at the right, the song playing at the bottom](pictures/all-music.jpg)

**This is version 0.9.0, a test version.** It works on the computer it was made on, and has hardly been tried anywhere else. [What does not work yet](#what-does-not-work-yet) is written down below; please tell us what else you find.

## What It Does

- **Your folders, one long list.** The whole library in the order of your folders, to scroll from end to end, with large covers or as compact rows. It knows two ways of keeping music, and finds out by itself which is yours: Genre/Artist/Album, with your genres at the right, or Artist/Album, with the letters there. (If it guesses wrong: Settings, Library.) Albums and artists have pages of their own, and the filter understands questions, such as `samplerate > 48000` or `genre is Jazz and date >= 2015`.
- **Bit-perfect, and only when it is true.** Give the player a DAC for itself, with the player's volume at 100 %, and every sample of a lossless file leaves it as it is in the file: we compared them one by one, with a stand-in for a DAC, from 44.1 kHz with 16 bits to 192 kHz with 24. Only the first three seconds after the player takes the DAC differ, because it comes up gently. (Turn your amplifier down first. If your DAC can turn itself down, the test in Your Gear finds out; then the samples stay untouched at lower volumes too.) The line at the bottom says so in gold; when something changes the sound, the volume, the equaliser or your desktop's mixer, it says that instead.
- **Careful with your ears.** A DAC the player has for itself starts low the first time, and keeps its own level after that. Pull it out and the music pauses, instead of going on somewhere else.
- **An equaliser, with curves for more than 6,000 headphones** from [OPRA](https://github.com/opra-project/OPRA), made by AutoEq, oratory1990 and others, and our own Audiophile Heaven Blend. Up to 32 bands, `ParametricEQ.txt` in and out, and a key that compares at the same loudness. Crossfeed, balance, width, tube warmth and a few more are there if you want them; all are off until you switch them on.
- **What is really in the file.** Loudness, dynamic range, true peak, real bit depth, and signs that a "lossless" file was once an MP3. Filters find the damaged files, and Library Health lists what you have twice, what has no cover and what has a tiny one.
- **Blind tests.** Hear for yourself whether you can tell a FLAC from an MP3: the same passage, at the same loudness, without knowing which is which.
- **Your music on your portable player.** Playlists or whole folders go onto a memory card or a player, and each copy is checked. 32-bit files, which many portable players refuse, can be made 24-bit FLAC on the way.
- **Five visualizers** that follow what you hear: bars and spectrum on a stage, VU meters, silk, and a turntable that spins up and coasts down.
- And what you expect: gapless albums, crossfade, playlists as ordinary files beside your music, favourites, a history, lyrics from your files, CUE sheets as single songs, a converter, a mini player, media keys.

It plays FLAC, ALAC, WAV, AIFF, WavPack, Monkey's Audio, MP3, AAC, Ogg Vorbis, Opus and DSD.

<p>
<img src="pictures/now-playing.jpg" width="49%" alt="Now Playing: the cover large, the song's waveform, Bit-perfect in gold, and what comes next">
<img src="pictures/visualizer.jpg" width="49%" alt="The turntable visualizer: a spinning record that glows where the needle is">
</p>
<p>
<img src="pictures/sound.jpg" width="49%" alt="The Sound page: the way of the sound from the file to the DAC, and the equaliser with its bands">
<img src="pictures/headphones.jpg" width="49%" alt="The list of headphones from OPRA, with the curves for the Sennheiser HD 600">
</p>

*The library in the pictures is an example, playing to our stand-in for a DAC. The covers are Dance Gavin Dance's: they belong to the band and its label, and are here only to show the player.*

It is free to use, with no adverts, no account and no tracking. We listened to the network while we used the player, from its first start on: it sent nothing. It goes online only when you ask it to: lyrics from [LRCLIB](https://lrclib.net), if you switch that on (it then sends the song's title, artist, album and length), and links that open in your browser.

## Install It

Everything is on the [page of releases](https://github.com/audiophileheaven/audiophile-heaven-music-player/releases).

**Arch Linux and CachyOS, up to date:** download the package, then

```bash
sudo pacman -U audiophile-heaven-music-player-0.9.0-1-x86_64.pkg.tar.zst
```

**Other Linux systems with glibc 2.35 or newer** (Ubuntu 22.04, Debian 12, Fedora 36 and later): download the AppImage, allow it to run, and start it. Nothing gets installed.

```bash
chmod +x Audiophile-Heaven-Music-Player-0.9.0-x86_64.AppImage
./Audiophile-Heaven-Music-Player-0.9.0-x86_64.AppImage
```

If it says something about FUSE, install your system's package `fuse3`, or start it with `--appimage-extract-and-run`.

Then choose the folder your music is in. The player reads your songs and never changes them. It makes one folder of its own beside them, "Audiophile Heaven Playlists", for your playlists, your favourites and your listening history, so they are still there on another computer. The history has a switch on its page.

**You need** a 64-bit PC (x86-64). A graphics driver with OpenGL 3.3, which nearly every card since 2010 has, draws the visualizers; without one the player still runs, in simpler shapes and without them.

## What Does Not Work Yet

- **DACs are the big unknown.** We test with a stand-in for a sound card that writes down every sample. Real DACs differ, above all in how they answer to their volume. **Turn your amplifier down before the first song**, and tell us how yours behaves.
- **AMD and Intel graphics** have not been tried on a real card. The player and its visualizers draw correctly with Mesa, the driver these cards use, but we could try only its software renderer.
- **Desktops other than KDE Plasma** have not been tried, except that the player starts and plays in a bare Ubuntu 22.04.
- **Windows and Mac:** the Windows version is being made. There is no date.
- It cannot change the tags in your files, and it plays no radio and no streaming service.
- DSD is always turned into PCM on the way to the DAC. Packed DSD files (DST inside DFF) and Monkey's Audio files with floating-point samples do not play.
- Writing MP3 files needs LAME on your system (`lame`, `libmp3lame0`). Most desktops have it.
- On Wayland the mini player cannot stay above other windows by itself. In Plasma: right-click it in the task bar, More, Keep Above Others.
- It opens where the list begins, not at the song you stopped at. Your settings, playlists, favourites and history are kept.
- It does not update itself. A new version is a new download.
- The words in the player are English only.

It was made and tried on one computer: CachyOS, KDE Plasma, an NVIDIA RTX 4090, on Wayland and X11.

## Something Is Wrong?

[Open an issue](https://github.com/audiophileheaven/audiophile-heaven-music-player/issues/new/choose), or write to audiophileheavenreviews@gmail.com. Three things help most:

1. What you did, what you heard or saw, and what you expected.
2. The version (Settings, About), your Linux, your desktop, and your DAC.
3. What the line at the bottom of the player said about the sound.

If the player closed by itself, `coredumpctl info ah-music` often knows more. Read it before you send it: names of your folders may be in it.

## Licence And Source

You may use the player at home and at work, free of charge, and pass it on unchanged. Its source is not public, so this page holds the downloads, their texts and the place to report faults. (The files "Source code" that GitHub adds to every release hold only this page.) The whole licence is short: [`LICENSE`](LICENSE).

The player stands on the work of others: [Symphonia](https://github.com/pdeljanov/Symphonia) and [lofty](https://github.com/Serial-ATA/lofty-rs) read the files, [Opus](https://opus-codec.org), [WavPack](https://www.wavpack.com) and Monkey's Audio decode theirs, [libsndfile](https://libsndfile.github.io/libsndfile/) and the [SoX Resampler](https://sourceforge.net/projects/soxr/) convert, [OPRA](https://github.com/opra-project/OPRA) and the people behind it give the headphone curves (CC BY-SA 4.0), and the letters are [Manrope](https://github.com/googlefonts/manrope). Everybody's names and licences come with the player (Settings, About, Licences and sources). The source of libsndfile, the SoX Resampler, Symphonia and UniFFI, whose licences ask for it, lies beside the downloads: `audiophile-heaven-music-player-0.9.0-sources-of-others.tar`.

The small program that starts the AppImage is the [AppImage project's](https://github.com/AppImage/type2-runtime), with libfuse, squashfuse, zstd, zlib, mimalloc and musl built in. Its source, the source of libfuse (LGPL 2.1) with a written offer for it, and the licences of all of them are in the same archive, in `start-program/`.

<a href="https://slint.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="pictures/MadeWithSlint-logo-dark.svg"><img src="pictures/MadeWithSlint-logo-light.svg" width="180" alt="Made with Slint"></picture></a>

Made by [Audiophile Heaven](https://www.audiophile-heaven.com). For films and music videos there is our [video player](https://github.com/audiophileheaven/audiophile-heaven-video-player).
