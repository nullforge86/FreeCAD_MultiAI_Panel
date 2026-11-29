[← Prev: Project structure](project-structure.md) | [Home](../README.md)

# Known limitations

## Language

| Limitation | Details |
|------------|---------|
| The interface is German only | These docs use English names. Buttons can be matched by their emoji, and the [interface page](oberflaeche.md#the-ten-panels) lists the German labels |
| Error translation goes into German only | 🐛 AI explains and 🔧 AI fix still work with the original English message |
| Voice control understands German only | The available speech models and commands are German |

## AI

| Problem | Cause | What helps |
|---------|-------|------------|
| FC12 and FC13 are blocked for Ollama | Local models fail at PartDesign and at continuing existing code | Use Claude or GPT-4o. For simple parts with Ollama, use FC11 or FC14 |
| Ollama writes poor FreeCAD code | General models know little about the FreeCAD API | `ollama pull qwen2.5-coder:7b` and the 🔤 technical language mode |
| Ollama is not found | The service is not running | Start it with `ollama serve` |
| Large files over about 2,000 lines | The model's context window is limited | Send only the relevant part, or use the project context |
| Stopping a request waits for the next chunk | The stream is closed when the next line arrives, not in the middle of a read | A provider that stops responding completely ends after the 120 second timeout |
| API keys are stored unencrypted | FreeCAD's settings have no encryption | Use restricted keys, or keep the key in a file with `file:/path` |

## Running code

| Problem | Cause | What helps |
|---------|-------|------------|
| Stopping a run only takes effect between Python lines | A FreeCAD operation already running in C++ cannot be interrupted | Wait for the operation to return. The stop follows at the next line |
| 🧪 Test only protects the FreeCAD document | The trial run rolls back the document transaction, nothing else | Be careful with code that writes files or changes settings |

## Installation

| Problem | Cause | What helps |
|---------|-------|------------|
| Emojis show as empty outlines in Flatpak | The sandbox blocks the system emoji fonts | Use the native package or the AppImage |
| Packages with C libraries fail in Flatpak | The sandbox lacks the libraries | Use pure Python packages. Spell checking uses `pyspellchecker` for that reason |
| Workbench does not appear | Wrong folder name, or wrong `Mod` folder | See [Requirements & installation](requirements.md#finding-the-mod-folder) |

---

[← Prev: Project structure](project-structure.md) | [Home](../README.md)
