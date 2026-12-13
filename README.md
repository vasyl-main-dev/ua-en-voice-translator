# UA ↔ EN Voice Translator

A Windows desktop application for Ukrainian ↔ English voice and text translation. Speak into the microphone or type a sentence to see the original text and its translation side by side. After the models have been downloaded, recognition and translation run locally without an internet connection.

![English-to-Ukrainian voice translation in the Windows CPU build](docs/images/offline-translation.webp)

*English-to-Ukrainian microphone translation on the Windows CPU build. This build was also tested with the computer disconnected from the internet.*

## Features

- Translate typed text in either direction.
- Translate speech continuously while recording. Press **⇄** to switch languages and **Копіювати переклад** to copy the result.
- See the transcript as audio fragments are recognized and the translation as sentences are completed.
- Run both models on the CPU. The source version also supports NVIDIA CUDA with a CPU fallback.

## Install on Windows

Use Windows 10 or 11 x64 on an Intel or AMD processor. A microphone is required for voice input. The recommended configuration is 16 GB of RAM and 8–12 GB of available disk space for the application and models.

| Package | Model setup |
| --- | --- |
| **Online** | Downloads Whisper `medium` and NLLB-200 on first use. It caches the models in `%LOCALAPPDATA%\UA-EN Voice Translator\models` for later offline use. |
| **Offline** | Includes both models and can be installed and used without internet access. |

Both installers bundle the Python runtime and use the CPU. Download the **Online** Windows x64 ZIP from [GitHub Releases](https://github.com/vasyl-main-dev/ua-en-voice-translator/releases), extract it, and run the Setup executable. Development builds, including the Offline package, are available from successful [GitHub Actions runs](https://github.com/vasyl-main-dev/ua-en-voice-translator/actions/workflows/build-windows-installers.yml) while their artifacts are retained.

The Windows installers are unsigned. Windows Smart App Control can block their execution when enabled.

## Use the application

1. Choose the source and destination languages with **⇄**.
2. Type or paste text and select **Перекласти текст**. For microphone input, select **Почати переклад** and start speaking.
3. Select **Зупинити** to stop recording and process the remaining audio.

The first translation may take longer while the models load. In microphone mode, the app typically closes a speech fragment after about 700 ms of silence. It splits uninterrupted speech after 12 seconds with a short overlap and removes duplicate words at the boundary. The total delay depends on the processor, phrase length, and sentence boundaries.

## How it works

- [PySide6 interface](app/ui/main_window.py) displays the source text and translation. Translation workers process model operations outside the interface thread.
- The [continuous translation worker](app/workers/continuous_translation_worker.py) records microphone input while earlier fragments are being processed. It passes recent words as context and sends complete sentences to the translator.
- [faster-whisper](app/services/speech_recognizer.py), backed by CTranslate2, converts speech to text with Whisper `medium`. It uses `int8` on CPU and `int8_float16` on compatible NVIDIA GPUs.
- The [translation service](app/services/translator.py) uses Meta's [NLLB-200 Distilled 600M](https://huggingface.co/facebook/nllb-200-distilled-600M) in both directions.
- PyInstaller bundles the application, Inno Setup builds the Windows packages, and GitHub Actions checks that the packages install and the installed application starts in CPU mode.

## Run from source

Use Python 3.14 on Windows. From the repository root, create a virtual environment and install one dependency profile.

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

For a compatible NVIDIA GPU, use `requirements-nvidia.txt` in place of `requirements.txt` when setting up the virtual environment. To force CPU mode for diagnostics, set `$env:VOICE_TRANSLATOR_DEVICE = "cpu"` before launch. The source version accepts `auto`, `cpu`, and `cuda`.

Run the automated tests with:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests
```

Manual microphone and model checks are available in the repository root.

## Build Windows installers

Install Python 3.14 and Inno Setup 6. With the virtual environment active, run the command for the desired package:

```powershell
.\scripts\build_windows.ps1 -Mode online
.\scripts\build_windows.ps1 -Mode offline
```

Setup executables are written to `installer_output`. The Offline build downloads its model files to `build/offline_models` before packaging.

## Version history

- `release/v0.1.0` — record first, then translate.
- `release/v0.2.0` — continuous microphone translation.
- `feature/translation-quality` — pause-aware speech segmentation, recognition context, and NLLB translation.
- `feature/windows-installers` — Online and Offline Windows packages, with installation and CPU startup verified in CI.
