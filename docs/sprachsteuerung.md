[← Prev: Feature overview](feature-overview.md) | [Home](../README.md) | [Next: AI workflow & presets →](ki-workflow.md)

# Voice control

With voice control you can open panels, trigger actions and dictate text into the editor or the AI question field. Speech recognition runs entirely on your computer. There is no external service, no API key, and no audio leaves the machine. It was built mainly for people who find mouse and keyboard hard to use.

Voice control currently understands **German** only. The commands below are therefore German words.

Open it with the 🎤 button in the toolbar (label: Sprache).

## Setup

There are two recognition engines. Install one or both:

```bash
pip install vosk             # fast and light
pip install faster-whisper   # slower, but much better with accents and dialects
```

On Flatpak, use the embedded Python as described in [Requirements & installation](requirements.md#installing-into-the-right-python).

**Whisper** downloads its `small` model (about 0.5 GB) on first use and caches it. If `faster-whisper` is installed, Whisper is the default.

**Vosk** needs a German model, which you download from [alphacephei.com/vosk/models](https://alphacephei.com/vosk/models) and unpack into `~/.cache/vosk/`. The large `vosk-model-de-0.21` (about 1.9 GB) recognises noticeably better than the small `vosk-model-small-de-0.15` (about 45 MB) and is used first if both are there. A model in a different location can be set with the environment variable `VOSK_MODEL_DE`.

The checkbox **🎯 Genauer (Whisper)** in the panel switches between the two engines.

**Recording** uses the system tools `parec`, `pw-record` or `ffmpeg`, whichever is present. They come with PulseAudio and PipeWire. PortAudio and `sounddevice` are deliberately not used, because they are missing in the FreeCAD Flatpak. The Flatpak needs microphone access (`--socket=pulseaudio`), which is usually granted already.

Without any model you can still type commands into the panel's text field.

## Listening

Click **🎤 Zuhören** or press **F4**, speak, then pause. Recognition stops by itself at the pause, so there is no key to hold down.

- The level bar moves when the microphone picks you up.
- The checkbox **Freihand** keeps listening after each command, for completely hands-free use.
- The model loads once in the background when the panel opens. The large Vosk model takes about 15 seconds until the status says "Bereit". After that, every start is instant.

## Three modes

The mode is chosen with three large buttons that are always visible. That saves the extra step a dropdown would need.

| Button | Mode | Switch by voice |
|--------|------|-----------------|
| 🧭 Befehle | Commands for panels and actions | "befehle" |
| ✍ Editor | Dictation into the code editor | "diktat editor" |
| ✍ KI | Dictation into the AI question field | "diktat ki" |

## Commands

In 🧭 Befehle mode:

- **Panels:** "öffne …" or "schließe …" followed by a panel name, for example Dateien, KI, Einstellungen, Fehler, Tools or Werkzeuge.
- **Actions:** "speichern", "ausführen", "auswahl ausführen", "suche", "formatieren", "hilfe", "KI fragen".
- **"stop"** stops a running macro or AI request, or stops listening.
- **"rückgängig"** undoes the last change, like Ctrl+Z.

Actions with side effects, such as "neu laden" and "ausführen", ask before they run. Say **"ja"** to confirm or **"nein"** to cancel. A misheard word should never run a macro by accident.

## Dictation

In the two dictation modes, recognised words are inserted at the cursor.

- Punctuation is spoken: "neue zeile", "punkt", "komma", "fragezeichen", "doppelpunkt", "klammer auf", "klammer zu", "leerzeichen" and more.
- **"lösche"** removes the last word, so you can correct mistakes without the keyboard.
- **"abschicken"** in ✍ KI mode sends the dictated question to the AI right away.

## How accurate is it?

Whisper copes much better with individual pronunciation, accents and German dialects. Vosk is faster but gets confused more easily.

In command mode the recogniser is steered towards the known command words. Vosk gets a fixed word list, Whisper a prompt hint. On top of that, commands and panel names are matched loosely, so near misses still work: "schliese" or "schlisse" become "schließen", "ausfüren" becomes "ausführen".

Free dictation is harder and benefits most from Whisper or the large Vosk model. Neither engine learns your personal voice. Accuracy comes from the engine, the vocabulary hint and the loose matching.

## Tips and limits

- Speak clearly, leave a short pause at the end, and avoid background noise. Small models suffer most from noise.
- "stop" takes effect at the next recognised utterance, not in the middle of one.
- The recording tools mentioned above must be installed. On current Linux desktops with PipeWire or PulseAudio they normally are.

---

[← Prev: Feature overview](feature-overview.md) | [Home](../README.md) | [Next: AI workflow & presets →](ki-workflow.md)
