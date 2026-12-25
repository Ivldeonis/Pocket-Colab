# Pocket Colab

**Run your own Google Colab notebooks from your phone — sessions, notebooks, files, and an AI agent that writes and fixes cells, all in one small Android app.**

![Android](https://img.shields.io/badge/Android-9%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-native-7F52FF?logo=kotlin&logoColor=white)
![Languages](https://img.shields.io/badge/UI%20languages-20-blue)
![Status](https://img.shields.io/badge/status-in%20preparation-yellow)

> **Unofficial client.** Pocket Colab is not affiliated with, endorsed by, or
> sponsored by Google. Code runs in *your own* Google Colab account, and all
> Colab usage limits and terms apply.

> 🚧 **In preparation.** The app is being developed and tested now; there is
> no public download yet. This repository hosts the project page and the
> ready-to-run notebook templates below. Google sign-in is currently in
> Google's *Testing* mode, so only test users added by the developer can sign
> in; public sign-in will open after Google's OAuth verification.

## Features

- **Multiple Google accounts** — add several accounts and switch between them;
  sessions, notebooks and files are kept separate per account. This is honest
  account switching for people who genuinely use more than one account — not a
  way around Colab quotas.
- **CPU and GPU T4 sessions** — start a session with one tap, watch each step
  (requesting machine → allocated → kernel ready) with elapsed time, interrupt
  execution, and stop the session when you're done. A foreground notification
  keeps the session alive while the app is in the background.
- **Notebook library** — create, import (`.ipynb` file or GitHub URL), rename,
  duplicate and export notebooks. Cells are editable, autosaved, and outputs
  (text, errors, images) are stored with the notebook.
- **AI agent inside the notebook** — bring your own API key (OpenAI,
  OpenRouter, Gemini, or any OpenAI-compatible endpoint), pick a model from the
  live model list, give the agent a task, preview the cells it proposes, and
  apply them with one tap. If a cell fails, **Fix with agent** sends the error
  to the agent and offers a corrected cell. The agent never runs code on its
  own — you always press Run.
- **Agent skill presets** — General, Data & charts, ML & GPU, Web & APIs, and
  Files & automation modes focus the agent's instructions on your task.
- **Files both ways** — upload files from your phone into the session's
  `/content`, and download results back. After a run, new files appear in a
  **New files** card with download buttons.
- **20 UI languages** — English and Ukrainian are hand-written; the other 18
  are machine translations that native speakers are warmly invited to improve.

## How it works

1. **Sign in** with your Google account (browser OAuth with PKCE; tokens stay
   on your phone, encrypted with Android Keystore).
2. **Start a session** — pick the CPU or GPU T4 card and tap Start.
3. **Open or create a notebook** — from the library, a template below, a file,
   or a GitHub link.
4. **Run cells** yourself, or ask the **agent** to write them and fix errors.
5. **Download results** — generated files land in your phone's Downloads
   folder.

## Notebook templates

Ready-to-run notebooks live in [`notebooks/`](notebooks/). Open one from a
GitHub URL inside the app, or download the `.ipynb` and import it. Each
template explains which file to upload (Files tab → `/content`) and saves its
results with clear names so the app's New files card picks them up.

| Template | What it does | Machine |
| --- | --- | --- |
| [Vocal Removal](notebooks/vocal-removal.ipynb) | Demucs two-stem separation → `vocals.wav` + `no_vocals.wav` | GPU T4 recommended |
| [Transcribe Audio](notebooks/whisper-transcribe.ipynb) | faster-whisper speech-to-text → `transcript.txt` + `transcript.srt` | GPU T4 recommended |
| [Background Removal](notebooks/background-removal.ipynb) | rembg photo cut-out → transparent `output.png` | CPU or GPU |
| [Video to Audio](notebooks/video-to-audio.ipynb) | ffmpeg audio extraction → `audio.mp3` (+ 16 kHz WAV) | CPU |
| [Data & Charts](notebooks/data-charts.ipynb) | pandas + matplotlib starter → `chart.png` | CPU |

A machine-readable catalog is in
[`notebooks/index.json`](notebooks/index.json) for future in-app template
downloads.

## The AI agent (bring your own key)

Pocket Colab does not include an AI subscription and never sees your prompts.
You paste your own API key for OpenAI, OpenRouter, Gemini, or any
OpenAI-compatible endpoint; the key is stored encrypted on the device and sent
only to the provider you chose. The **Show available models** button queries
your provider's model list so you never have to guess model names. Agent
output is always shown as a preview first — nothing is added to your notebook
or executed without your tap.

## Privacy & security

- **No Pocket Colab server.** The app talks directly from your phone to Google
  (Colab) and, if you enable it, to your chosen AI provider.
- Google tokens and your AI API key are encrypted with **Android Keystore**
  and never leave the device except to their own services.
- Notebooks, account profiles and settings are stored locally on the phone.
- The in-app log never contains tokens or API keys.

## Limitations & status

- **Early access / Testing-mode sign-in** (see the note at the top): only
  developer-added test users can sign in until Google verification completes.
- **Unofficial API:** the app uses the same session endpoints as other Colab
  clients; Google can change them at any time, which may break the app until
  it is updated.
- **Colab limits apply:** free Colab has idle timeouts, session lifetime and
  GPU quotas. Pocket Colab keeps a heartbeat while a session is active, but it
  cannot promise a session will never be closed by Google.
- One active session per account; switching CPU ↔ GPU means stopping the
  current session first (files in `/content` are lost when a session stops —
  download what you need).
- Translations beyond English/Ukrainian are machine-made and await native
  review.

## Contributing

- **Translations:** native-speaker fixes for the 18 machine-translated
  languages will be especially welcome once the app is public.
- **Notebook templates:** new ready-to-run notebooks in `notebooks/` (with an
  entry in `notebooks/index.json`) are a great first contribution.
- **Bug reports:** please include the in-app log (Settings → Copy log) — it
  contains HTTP statuses but never tokens or keys.

## License

The notebook templates in this repository are free to use and adapt. The app
itself is not published yet; its license will be announced with the first
public release.
