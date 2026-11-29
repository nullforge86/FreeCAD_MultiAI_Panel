[← Prev: Ollama field report](OLLAMA_ERFAHRUNGEN.md) | [Home](../README.md) | [Next: Known limitations →](known-limitations.md)

# Project structure

A map of the repository for anyone who wants to read or change the code. Code comments and most identifiers are in German.

```
FreeCAD_MultiAI_Panel/
├── InitGui.py           FreeCAD loads this to register the workbench
├── main.py              Entry point, can also be run as a plain macro
├── package.xml          Metadata for FreeCAD's Addon Manager
├── Icon.svg             Workbench icon
│
├── core/                Basics shared by everything else
│   ├── params.py        Settings, presets, system prompt templates, API keys
│   ├── theme*.py        Colours, fonts and stylesheets for light, dark and high contrast
│   ├── highlighter.py   Python syntax highlighting
│   └── qt_compat.py     Lets the code run on PySide2 and PySide6
│
├── editor/              The editor itself
│   ├── editor.py        Coordinator that wires the parts together
│   ├── builders/        Builds toolbar, docks and the central widget
│   ├── controller/      Logic behind individual panels (files, snippets, library, preview …)
│   ├── subsysteme/      Actions, file handling, search, tabs, plan mode, accessibility
│   ├── widgets/         The code editor widget with autocompletion
│   ├── ki/              Everything AI: requests, streaming, prompts, presets,
│   │                    FC11 to FC14, project context, code correction and analysis
│   ├── fehler/          The error panel and its test sandbox
│   ├── sprache/         Offline voice control (Vosk, Whisper)
│   └── panel.py         The Helper tab (dyslexia assistant and vision)
│
├── ui/                  Dialogs and helpers: welcome dialog, accessibility settings,
│                        error translator
├── data/                Content without logic: snippets, API hints, presets, help texts,
│   │                    example code for the AI, provider formats, macro library
│   └── skills/          Domain knowledge that is added to prompts, such as fastener-hole.md
├── assets/              Provider icons and the demo GIF
├── docs/                This documentation
└── tests/               Tests that run with PySide6 and without FreeCAD
```

The pages on [AI workflow](ki-workflow.md), [macro generator](makro-generator.md) and the [Ollama field report](OLLAMA_ERFAHRUNGEN.md) explain how the files in `editor/ki/` work together.

GitHub Actions runs flake8 and pytest on every push to `main` (`.github/workflows/python-app.yml`).

---

[← Prev: Ollama field report](OLLAMA_ERFAHRUNGEN.md) | [Home](../README.md) | [Next: Known limitations →](known-limitations.md)
