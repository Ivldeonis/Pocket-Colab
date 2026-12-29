<div align="center">

<img src="docs/screenshots/icon.svg" width="110" alt="Pocket Colab icon">

# Pocket Colab

**Run your own Google Colab notebooks from your phone — sessions,
notebooks, files, and an AI agent that writes and fixes cells, in one
small Android app.**

![Android](https://img.shields.io/badge/Android-9%2B-3DDC84)
![Version](https://img.shields.io/badge/version-0.2.3-0e7c96)
![Languages](https://img.shields.io/badge/UI%20languages-21-blue)
![Kotlin](https://img.shields.io/badge/Kotlin-native-7F52FF)

</div>

> **Unofficial client.** Pocket Colab is not affiliated with, endorsed
> by, or sponsored by Google. Your code runs in *your own* Google
> Colab account, and all Colab usage limits and terms apply.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/sessions.svg" width="230" alt="Sessions"></td>
    <td align="center"><img src="docs/screenshots/notebook.svg" width="230" alt="Notebook with agent"></td>
    <td align="center"><img src="docs/screenshots/catalog.svg" width="230" alt="Notebook catalog"></td>
  </tr>
  <tr>
    <td align="center"><b>Sessions</b><br>CPU / GPU T4 cards,<br>step-by-step progress</td>
    <td align="center"><b>Notebook + agent</b><br>cells, outputs,<br>fix-with-agent</td>
    <td align="center"><b>Catalog</b><br>ready notebooks<br>from GitHub</td>
  </tr>
</table>

*Illustrative renders of the actual screens, not photos from a device.*

## Features

- **CPU and GPU T4 sessions** — start with one tap, watch each step
  (requesting machine → allocated → kernel ready) with elapsed time,
  interrupt execution, stop when done. A foreground heartbeat keeps
  the session alive while the app is in the background, so closing a
  browser tab no longer kills your work.
- **Notebook library** — create, import (`.ipynb` file or GitHub URL),
  rename, duplicate, export. Cells are editable and autosaved;
  outputs (text, errors, images) are stored with the notebook.
- **Notebook catalog from GitHub** — ready-to-run notebooks are listed
  in the app straight from this repository
  ([`notebooks/index.json`](notebooks/index.json)); tap to download
  into your library. New catalog notebooks appear by committing here,
  no app update needed. The catalog is cached for offline browsing.
- **AI agent inside the notebook** — bring your own API key (OpenAI,
  OpenRouter, Gemini, or any OpenAI-compatible endpoint), pick a model
  from the live model list, preview the cells the agent proposes, and
  apply with one tap. **Fix with agent** sends a failed cell's error
  to the agent and offers a corrected cell. The agent never runs code
  on its own — you always press Run. Skill presets: General, Data &
  charts, ML & GPU, Web & APIs, Files & automation.
- **Files both ways** — upload from the phone into the session's
  `/content`, download results back. After a run, new files appear in
  a **New files** card with download buttons.
- **Multiple Google accounts** — sessions, notebooks and files are
  kept separate per account. This is honest account switching for
  people who genuinely use more than one account, **not** a way
  around Colab quotas.
- **21 UI languages** — English, Ukrainian and Russian are
  hand-written; the other 18 are machine translations awaiting native
  review. The language follows your system by default.

## Sign-in, honestly

Two ways to sign in:

1. **Standard sign-in** — browser OAuth with the developer's own
   client. It is still in Google's *Testing* mode, so today it works
   only for test users the developer has enabled, until Google
   verification completes.
2. **Sign-in with a code** — for everyone: sign in in the browser,
   copy the code Google shows, paste it into the app. This is the
   same copy-paste flow other Colab clients use; it is unofficial and
   Google may close it at any time.

Tokens stay on your phone, encrypted with Android Keystore. There is
no Pocket Colab server: the app talks directly to Google and, if you
enable it, to your chosen AI provider. Your API key is stored
encrypted and sent only to that provider. The in-app log never
contains tokens or keys.

## How to get it

The APK is distributed by the author (currently via 4PDA and direct
links from the author); there is no GitHub release or Play Store
listing yet. This repository hosts the project page and the notebook
catalog. Android 9+ required. Updates install over the previous
version and keep accounts, notebooks and settings.

## Notebook templates

| Template | What it does | Machine |
| --- | --- | --- |
| [Vocal Removal](notebooks/vocal-removal.ipynb) | Demucs two-stem separation → `vocals.wav` + `no_vocals.wav` | GPU T4 recommended |
| [Transcribe Audio](notebooks/whisper-transcribe.ipynb) | faster-whisper speech-to-text → `transcript.txt` + `transcript.srt` | GPU T4 recommended |
| [Background Removal](notebooks/background-removal.ipynb) | rembg photo cut-out → transparent `output.png` | CPU or GPU |
| [Video to Audio](notebooks/video-to-audio.ipynb) | ffmpeg audio extraction → `audio.mp3` (+ 16 kHz WAV) | CPU |
| [Data & Charts](notebooks/data-charts.ipynb) | pandas + matplotlib starter → `chart.png` | CPU |

Each template explains which file to upload (Files tab → `/content`)
and saves results with clear names so the app's New files card picks
them up. To add a catalog notebook, put the `.ipynb` in `notebooks/`
and add an entry to [`notebooks/index.json`](notebooks/index.json)
(id, title, description, machine, file, tags).

## Limitations

- **Unofficial API:** the app uses the same session endpoints as
  other Colab clients; Google can change them at any time.
- **Colab limits apply:** free Colab has idle timeouts, session
  lifetime and GPU quotas. A T4 may be refused when the quota is
  exhausted or none are free — the app says so and offers CPU.
- One active session per account; switching CPU ↔ GPU means stopping
  the current session first, and files in `/content` are lost when a
  session stops — download what you need.
- Translations beyond English/Ukrainian/Russian are machine-made.

## Contributing

- **Notebook templates** for the catalog are a great first
  contribution (see above).
- **Translations:** native-speaker fixes are warmly welcome.
- **Bug reports:** include the in-app log (Settings → Copy log) — it
  contains HTTP statuses but never tokens or keys.

## License

The notebook templates in this repository are free to use and adapt.
The app itself is distributed by the author; its source is not in
this repository.
