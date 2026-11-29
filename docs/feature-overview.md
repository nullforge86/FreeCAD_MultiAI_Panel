[← Prev: Panels in detail](panels.md) | [Home](../README.md) | [Next: Voice control →](sprachsteuerung.md)

# Feature overview

Everything the workbench can do, in one list. The linked pages explain the details.

## Editor

- Several files open as tabs, with drag and drop
- Python syntax highlighting that follows the light or dark theme
- Line numbers, indentation guides, cursor position
- Autocompletion with Jedi (optional)
- Search and replace
- F5 saves and runs the whole macro in FreeCAD, F9 runs only the selection or the current line
- Pressing F5 during a run stops it at the next Python line
- Unlimited undo and redo
- Automatic backup before every AI replacement, up to three per file ([backups](fehler-und-backup.md#backups))
- Formatting with autopep8 (optional), otherwise a smart indentation fix
- Code tree, bookmarks, line operations and cleanup tools ([🔧 Tools](panels.md#-tools-werkz))

## AI

- 19 providers, local and in the cloud ([providers](setting-up-ai-providers.md))
- 41 task presets in six categories plus three one-click profiles ([presets](ki-workflow.md#ai-presets))
- Answers stream live and can be stopped at any time
- Beginner mode with detailed explanations, expert mode with short ones
- Plan mode: see new code in a dialog before it replaces anything
- Macros from plain language with an embedded 3D preview, FC11 to FC14 ([macro generator](makro-generator.md))
- JSON tool calling with FC14, so the AI can run safe FreeCAD operations directly
- The state of the open FreeCAD document can travel with every request
- A whole project folder as context, with files loaded on demand ([project context](ki-workflow.md#project-folder-as-context))
- Domain knowledge (skills) added automatically, for example screw and hole dimensions
- `AGENTS.md` for project-wide instructions, plus system prompt templates
- Image input for vision models ([helper tab](panels.md#-helper-helfer))
- Error panel that translates errors, lets the AI explain them or attempts a fix ([error panel](fehler-und-backup.md))

## Interface and accessibility

- Ten panels that you can move, group as tabs or detach ([interface](oberflaeche.md))
- Dark and light theme
- Built-in assistant that highlights the buttons it talks about, and a searchable help
- Offline voice control for commands and dictation ([voice control](sprachsteuerung.md))
- Font sizes, high contrast, larger buttons, keyboard mode, simple view, instant tooltips, reduced animations ([accessibility](panels.md#-access-zugang))
- AI answers in plain language on request

---

[← Prev: Panels in detail](panels.md) | [Home](../README.md) | [Next: Voice control →](sprachsteuerung.md)
