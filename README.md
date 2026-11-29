# FreeCAD MultiAI Panel

A Python and macro editor that runs inside FreeCAD and talks to an AI of your choice. You write or generate a macro, run it with F5, and when something breaks, the error panel explains what went wrong. It works with 19 AI providers, from a local Ollama model on your own machine to Claude, ChatGPT or Gemini in the cloud.

![FreeCAD MultiAI Panel demo](assets/ki-makro-editor-demo.gif)

<sub>Recorded with [Peek](https://github.com/phw/peek) on Linux.</sub>

## Why this exists

Writing FreeCAD macros has a steep entry. The API is large, error messages are terse, and examples are scattered. This workbench tries to lower that barrier for everyone: people who code every day, people who just started, and people who need larger fonts, a keyboard-only workflow or voice input. Accessibility was part of the design from the start, not an add-on.

The AI is treated as a tool, comparable to a compiler or a calculator. It answers questions, suggests code, helps track down bugs and explains error messages. You stay in charge. Nothing is replaced without your action, and every replacement creates a backup first.

AI models make mistakes. They misread requirements, invent API calls that do not exist and sometimes produce code that runs but does the wrong thing. Read generated code before you use it. The [Ollama field report](docs/OLLAMA_ERFAHRUNGEN.md) describes in detail what goes wrong with local models and what the editor does to catch it.

## Getting started

1. Install the one required package: `pip install requests`
2. Put the repository into FreeCAD's `Mod` folder. The folder must be named exactly `FreeCAD_MultiAI_Panel`.
3. Restart FreeCAD and switch to the workbench **FreeCAD MultiAI Panel**.
4. The welcome dialog asks which AI provider you want to use. Pick one, enter a key if needed, or skip it and set it up later.

Where the `Mod` folder lives depends on your system and FreeCAD version. [Requirements & installation](docs/requirements.md) covers Linux (AppImage and Flatpak), Windows and macOS.

> **About the interface language:** the user interface is in German. This documentation uses English names for buttons and panels, but the emoji on each button is the same as in the app, so you can always match them by icon. The [interface page](docs/oberflaeche.md) has a table with the German labels.

## What it can do

- **Editor:** tabs, syntax highlighting, optional Jedi autocompletion, light and dark theme, search and replace.
- **Run inside FreeCAD:** F5 saves and runs the whole macro, F9 runs only the selected lines. Pressing F5 again stops a running macro.
- **19 AI providers:** Ollama (local), Anthropic, OpenAI, GitHub Copilot, Gemini, DeepSeek, Groq, Mistral, OpenRouter and more, plus 41 ready-made task presets.
- **Macros from plain language:** describe a part, get a FreeCAD macro, and look at the result right away in an embedded 3D preview (presets FC11 to FC14).
- **Project context:** point the AI at a project folder. It receives a compact map of files, classes and functions and loads individual files on its own when it needs them.
- **Error panel:** shows runtime errors, translates them into plain German, lets the AI explain them or try a fix.
- **Offline voice control:** open panels, trigger actions and dictate text with Vosk or Whisper. Nothing leaves your computer.
- **Accessibility:** beginner and expert mode, adjustable font sizes, high contrast, larger buttons, keyboard mode, plain-language answers.

The [feature overview](docs/feature-overview.md) has the complete list.

## Documentation

The pages are meant to be read in order, and each one links to the previous and the next page. You can also jump straight to the topic you need.

| # | Topic | Page |
|---|-------|------|
| 1 | Quick start | [quick-start.md](docs/quick-start.md) |
| 2 | Requirements & installation | [requirements.md](docs/requirements.md) |
| 3 | First start and welcome dialog | [erststart.md](docs/erststart.md) |
| 4 | The user interface | [oberflaeche.md](docs/oberflaeche.md) |
| 5 | Panels in detail | [panels.md](docs/panels.md) |
| 6 | Feature overview | [feature-overview.md](docs/feature-overview.md) |
| 7 | Voice control | [sprachsteuerung.md](docs/sprachsteuerung.md) |
| 8 | AI workflow & presets | [ki-workflow.md](docs/ki-workflow.md) |
| 9 | Setting up AI providers | [setting-up-ai-providers.md](docs/setting-up-ai-providers.md) |
| 10 | Macros from a description (FC11 to FC14) | [makro-generator.md](docs/makro-generator.md) |
| 11 | Snippets, API hints & direct tools | [snippets-und-werkzeuge.md](docs/snippets-und-werkzeuge.md) |
| 12 | Macro library | [makro-bibliothek.md](docs/makro-bibliothek.md) |
| 13 | Error panel & backups | [fehler-und-backup.md](docs/fehler-und-backup.md) |
| 14 | Keyboard shortcuts | [keyboard-shortcuts.md](docs/keyboard-shortcuts.md) |
| 15 | Ollama field report | [OLLAMA_ERFAHRUNGEN.md](docs/OLLAMA_ERFAHRUNGEN.md) |
| 16 | Project structure | [project-structure.md](docs/project-structure.md) |
| 17 | Known limitations | [known-limitations.md](docs/known-limitations.md) |

## License

MIT, see [LICENSE](LICENSE). You can use, change and share it freely.
