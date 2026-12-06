# Śeṣa · शेष

An epic of deep time, from the first fire to the last cold, told twice:

- `en/` — **Song of the Remainder** (English, 14 cantos, 101 ślokas)
- `hi/` — **शेष संहिता** (Hindi, 3 maṇḍalas, 14 sūktas, 80 ṛcās)

Each version is narrated section by section, with sitar behind the voice.
The site is plain static files: no build step, no server code.

## Put it on GitHub Pages

1. On GitHub, create a new **public** repository, for example `sesha`.
2. Unzip this package. Open the `sesha` folder.
3. In the repository, choose **Add file → Upload files** and drag in
   everything inside the folder: `index.html`, `README.md`, and the two
   folders `en` and `hi`. Keep the folders as folders. Commit.
4. Go to **Settings → Pages**, choose **Deploy from a branch**, branch
   `main`, folder `/ (root)`, and save.
5. After a minute or two the site is live at
   `https://<your-username>.github.io/sesha/`.

Upload from a computer: a phone's file picker does not keep folders.

To add it to an existing Pages site instead, drag the whole `sesha`
folder into that repository; it will be served at `/sesha/`.

## What is inside

```
index.html          the front door, with links to both versions
en/index.html       the English page
en/audio/           15 narration tracks (MP3)
en/sitar/           23 recorded sitar notes (MP3)
hi/index.html       the Hindi page
hi/audio/           15 narration tracks (MP3)
hi/sitar/           23 recorded sitar notes (MP3)
```

All paths are relative, so the site works at any address. The only
outside request is to Google Fonts; if it fails, system fonts are used.
Do not rename the `audio` and `sitar` folders or the files in them.

## Sound: what it is, and credits

- **Narration and verse.** A synthetic voice, rendered beforehand with
  Kokoro-82M (hexgrad), an open-weight text-to-speech model under the
  Apache 2.0 licence, run through the kokoro-onnx package (thewh1teagle,
  MIT licence). No person recorded these words.
- **Sitar.** Recorded notes from the FluidR3_GM sound library (Frank
  Wen), as packaged in the midi-js-soundfonts collection (B. Gleitzman),
  under Creative Commons Attribution 3.0. Keep this credit if you
  republish the files. What the sitar plays is arranged by the page.
- **Source verses.** The mantras and ślokas quoted in each section are
  from the Ṛgveda, the Yajurveda, an Upaniṣad, the Mahābhārata and the
  Purāṇas. The new verse around them is original.

Full sources and method notes are at the end of each version.
