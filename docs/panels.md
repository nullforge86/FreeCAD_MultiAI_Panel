[← Prev: The user interface](oberflaeche.md) | [Home](../README.md) | [Next: Feature overview →](feature-overview.md)

# Panels in detail

This page walks through every panel in toolbar order. The German label from the app is shown in brackets after each heading.

- [⚙ Settings](#-settings-einst)
- [🤖 AI panel](#-ai-panel-ki)
- [🎛 Actions](#-actions-akt)
- [🧩 Snippets & API](#-snippets--api)
- [📂 File browser](#-file-browser-dat)
- [🧰 Tools & Library](#-tools--library-tools--bib)
- [🔧 Tools](#-tools-werkz)
- [🎤 Voice control](#-voice-control-sprache)
- [⚠ Error panel](#-error-panel-fehler)
- [♿ Help & Access](#-help--access-hilfezugang)

## ⚙ Settings (Einst.)

Everything that controls how the AI behaves. The panel scrolls, so all sections stay reachable in a small dock.

**Quick start.** Three buttons set template, temperature, mode and thinking to values that work well together:

- **🎯 FreeCAD Code:** Part-Script template, temperature 0.2, expert mode
- **💬 Explanation:** Python Expert template, temperature 0.7, beginner mode
- **🧠 Thinking:** Part-Script template with Extended Thinking (Anthropic only)

**AI source.** A dropdown with all 19 providers. 🔄 fetches a fresh model list from the provider. 🔌 runs a connection test without sending an AI request: for Ollama it checks whether the service answers, for cloud providers whether a key is stored. The result appears below the model box.

**Preset.** A menu button. The five ★ quick presets sit at the top level, the other categories (🔧 Code, ⚡ FC: Performance, 🧱 FreeCAD: Create, 🔍 FreeCAD: Analyse, 📦 FreeCAD: Extend) open as submenus. The [AI workflow](ki-workflow.md#ai-presets) page lists them.

**Model parameters.** Temperature from 0.0 to 2.0, plus Top-P, Top-K, Max Tokens and Context. For code, 0.0 to 0.3 works best. For explanations and documentation, 0.5 to 0.8 reads more naturally. All values are stored per model and come back when you switch to that model again. **Context** is the context window that Ollama receives as `num_ctx`.

**Mode.** 🟢 **Beginner** gives detailed answers in plain language, 🔵 **Expert** keeps them short and technical. The choice is remembered.

**Colour scheme.** 🌙 Dark or ☀ Light. Takes effect immediately and is remembered.

**API keys.** One key per provider, saved automatically. Instead of the key itself you can enter `file:/path/to/keyfile`. The key is then read from that file each time it is needed, which helps if you rotate keys or don't want them in FreeCAD's settings.

**System prompt addition.** Your own instructions for the AI. The 📋 button loads a template that you can edit afterwards:

| Template | Purpose |
|----------|---------|
| 🧱 FreeCAD Part-Script | Forces `Part.makeBox` with `.cut()` instead of the error-prone `Part::Cut` feature |
| 🤖 FreeCAD AI FC14 JSON Tools | For JSON tool calling with FC14 |
| 🐍 Python Expert | General coding |
| 🔍 Code Analysis | Structured error analysis with line numbers |
| 📐 Parametric Model | All dimensions as constants, complete script |
| 🛡 Security Review | Findings rated critical, medium or low |

If your text starts with "You are", it replaces the built-in base prompt completely. Anything else is appended to it.

**Retention.** How many chat sessions are kept (default 20).

**Auto-insert.** When switched on, the AI response is inserted at the marked position as soon as streaming ends, just as if you had clicked ➕ Insert. Leave it off if you want to read the answer first.

**Thinking (Anthropic).** Off by default. When on, Claude gets a thinking budget of 8,000 tokens. Temperature and Top-P are left out of the request because the API does not accept them together with thinking. Other providers ignore this switch.

## 🤖 AI panel (KI)

Where you talk to the AI. Question, code and answer share one field, split into three areas that you can resize by dragging the borders between them:

- **❓ Question** at the top. Anything you type here takes priority over the selected preset.
- **Code block** in the middle. Paste the code the question is about. Typing `/` followed by a snippet name opens snippet completion.
- **AI response** at the bottom, streamed live.

🤖 Ask sends question and code together.

Further down:

- **📌 Project context** is a collapsible section at the bottom. Text you put here goes along with every request as background. Below it you can choose a project folder, which is explained under [Project folder as context](ki-workflow.md#project-folder-as-context).
- **Search and replace** with Ctrl+F works inside the panel.
- **💾 Save session** writes chat history, last response, provider and model to a `.json` file. **📂 Load session** restores it.
- **🧹 Reset history** clears the conversation.

The chat history stays in place between questions, so follow-ups build on earlier answers. Once it grows past 5,000 characters, the oldest part is summarised automatically.

## 🎛 Actions (Akt.)

All buttons for working with AI responses and files, grouped by purpose.

**AI input**

| Button | What it does |
|--------|--------------|
| 📥 Load | Copies the code selected in the editor into the AI input |
| 🔍 Mark | Finds the AI input in the editor and highlights it |
| 🗑 Clear | Empties the AI input |

**AI actions**

| Button | What it does |
|--------|--------------|
| 🤖 Ask | Sends the request with the current preset. Turns into ⏹ Stop while the answer streams |
| 🔎 Analyse | Explains the entire file, no selection needed |
| 🔍 Plan | Plan mode: shows the new code in a dialog before anything is replaced |
| ✅ Replace | Replaces the highlighted block with the AI response, after creating a backup |
| ➕ Insert | Inserts the AI response after the highlighted block |
| 👁 Preview | Runs the AI response (or the editor code) in FreeCAD and opens a 3D view as an editor tab |

You don't need a button to run your own code. **F5** runs the whole macro, **F9** only the selected lines.

**File**

| Button | What it does |
|--------|--------------|
| 💾 Save | Saves the current file |
| 💾✕ Save & close | Saves and closes the tab |
| ↺ Reload | Loads the file from disk again and discards unsaved changes |
| ↩ Backup | Loads the newest backup into the editor |

**Editor**

| Button | What it does |
|--------|--------------|
| ☰ Select all | Selects all code |
| ✕ Delete | Deletes the selection |
| ✨ autopep8 / 🪄 Indent | Formats the code. Without autopep8 installed, only indentation is fixed |

**Library**

| Button | What it does |
|--------|--------------|
| 📚 Save | Saves the editor content to the macro library |
| 🤖📚 AI→Lib | Saves the AI response to the library, marked as AI-generated |

## 🧩 Snippets & API

One panel with two sub-tabs.

### 📦 Snippets

**Built-in snippets** work offline and are sorted into Document, Part, Sketcher, Mesh, Draft and PartDesign. Click one to see a preview. **↪ Into editor** or a double-click inserts it at the cursor, **📋 Copy** puts it on the clipboard.

**Your own snippets:** select code in the editor, click **💾 Save selected code as snippet** and give it a name. It appears under ⭐ My snippets and is stored permanently in FreeCAD's settings.

**Online snippets** come from the official FreeCAD repository on GitHub. Previews load in the background, so the interface does not freeze, and the last 50 previews are cached.

**Quick access from the AI input:** type `/` and a list pops up. Keep typing to filter it, then press Enter or click to load the snippet.

### 💡 API hints

An offline reference for the most important FreeCAD Python commands, covering App, Part, Sketcher, Mesh, Draft, Placement, Selection and GUI/View. The search field accepts several words at once, for example `part shape` or `mesh vector`. Click a command to see its description, and **📋 Copy signature** to paste it wherever you need it.

## 📂 File browser (Dat.)

- **Navigation:** ⬆ one folder up, 🏠 home folder, 📁 macro folder. The path field below accepts a path directly, Enter jumps there.
- **Filter:** only `.py`, only `.FCMacro`, or all files.
- **Double-click:** opens `.py` and `.FCMacro` files in the editor. For other files it copies the path.
- **Right-click:** open in editor, navigate here, set as macro folder, new file here, copy path, add bookmark.
- **Bookmarks:** the ☆ button remembers the current folder.

## 🧰 Tools & Library (Tools & Bib.)

One panel with two sub-tabs.

### 🛠 AI tools (KI-Tools)

Three collapsible sections.

**📄 FreeCAD document context.** The state of the open document (objects, types, placements) is added to every AI request, so the AI knows what you are working on.

**🛠 Direct tools.** Ready-made FreeCAD operations that you fill in like a form, without writing code:

| Tool | Parameters |
|------|------------|
| Create primitive | Box, cylinder, sphere, cone or torus, with dimensions and position |
| Boolean operation | Cut, Fuse or Common, with base and tool object |
| Set placement | Object name, X/Y/Z, rotation axis and angle |
| List objects | None. Shows all objects with their TypeId |
| Run macro | Any Python code, as a fallback |
| List project files | Shows the files of the chosen project folder |
| Read project file | Shows the content of one file from the project |
| Search project | Searches the project folder for a term |

Operations that change the document run inside a FreeCAD undo transaction, so Ctrl+Z in FreeCAD takes them back. The three project tools only read. The result can be run (▶ Run), copied into the editor (📥 Into editor) or appended (➕ Append).

**📋 Log.** Every execution with time, ✅ or ❌ and its output. 🗑 clears the log.

### 📚 Library (Bibliothek)

Your own macro collection. Described on the [macro library](makro-bibliothek.md) page.

## 🔧 Tools (Werkz.)

Editing helpers for the code in the editor.

**Code tree.** All `def` and `class` definitions of the current file. A double-click jumps to the definition.

**Navigation**

| Function | How |
|----------|-----|
| Jump to line | Enter a line number and press Enter |
| Bookmarks | ＋ sets one, ↑ ↓ move between them, 🗑 deletes |

**Edit & check**

| Button | What it does |
|--------|--------------|
| → Indent / ← Unindent | Shifts the selection by four spaces |
| # Toggle | Comments lines in or out |
| ⧉ Duplicate | Duplicates the selection or line |
| ✂ Delete | Deletes the selection or line |
| ⬆ / ⬇ Move | Moves lines up or down |
| ABC / abc / Abc | Changes the case |
| ↺ Statistics | Counts lines, comments, functions, classes, imports and characters |
| ▶ Syntax check | Checks the Python syntax and reports the line of the first error |

**Cleanup**

| Button | What it does |
|--------|--------------|
| ␣ Trailing spaces | Removes spaces at line ends |
| ⬜ Max 2 blank lines | Reduces longer runs of blank lines to two |
| ¶ Trailing blank lines | Removes blank lines at the end of the file |
| Remove BOM | Removes the UTF-8 byte order mark |

## 🎤 Voice control (Sprache)

Control the workbench by voice and dictate text into the editor or the AI question field. Recognition runs entirely on your computer. Click **🎤 Zuhören** or press **F4**, speak, and pause. Recognition stops on its own at the pause. Three large buttons switch between commands (🧭 Befehle), dictation into the editor (✍ Editor) and dictation into the AI question (✍ KI).

Setup and the full command list are on the [voice control](sprachsteuerung.md) page.

## ⚠ Error panel (Fehler)

Output, runtime errors and the test sandbox share a single field at the bottom of the window. The buttons above it test AI code, translate the error into German and back, let the AI explain the error or try to fix it. The [error panel & backups](fehler-und-backup.md) page explains it in detail.

## ♿ Help & Access (Hilfe+Zugang)

One panel with four tabs: 🤝 Assist., 🔧 Helper (Helfer), ♿ Access (Zugang) and ❓ Help (Hilfe). F1 opens it directly.

### 🤝 Assist.

An assistant that answers questions about the editor itself and points at the right buttons.

1. Open the ♿ panel and switch to the 🤝 Assist. tab.
2. Ask something like "how do I translate an error?" or "how do I set up Ollama?".
3. Press ❓ Ask or Enter.

The answer comes as numbered steps. The panels and buttons it mentions light up one after another, about two seconds apart, and closed panels open on their own. The assistant uses whichever provider is selected in ⚙ Settings. With Ollama it gets a shorter system prompt that suits small local models. 🗑 Clear history empties the chat.

**🔤 Technical language mode.** A switch at the top of the tab. When it is on, the assistant does not answer questions but turns a free description into precise FreeCAD terms:

```
Input:   Sphere 30mm radius. Cylinder 10mm radius 60mm height through the centre

Output:  Part::Sphere Radius=30 mm, centre at origin.
         Part::Cylinder Radius=10 mm, Height=60 mm, Placement.Base=App.Vector(0, 0, -30).
         Part::Cut: Base=sphere, Tool=cylinder.
```

You check the result, correct it if needed and paste it into FC11. Local models produce much more reliable code from this kind of input than from free text. The background is in the [Ollama field report](OLLAMA_ERFAHRUNGEN.md#new-insights-natural-language-vs-technical-terminology).

### 🔧 Helper (Helfer)

Two functions for people who find writing or describing things hard.

**Dyslexia assistant.** Write freely, spelling mistakes included, and the AI turns it into a clean FreeCAD description:

```
i need a box with hole to screw on the wall
→ "A rectangular bracket with a mounting hole for wall attachment"
```

Spelling is checked while you type (with `pyspellchecker` installed). A diff view shows what was changed, red for removed and green for added text. The result can go straight into the editor.

**Text and image to the AI (vision).** Attach an image with 📎, paste it from the clipboard with Ctrl+V or 📋, or drag the file into the input. A thumbnail with the image size appears, ✕ removes it. If the selected model cannot process images, you get a warning. The accepted formats depend on the provider:

| Provider | Vision models | Formats |
|----------|---------------|---------|
| Ollama | llava, bakllava, moondream, minicpm-v | JPEG, PNG, WebP, GIF, BMP |
| Anthropic | Claude 3 and newer | JPEG, PNG, GIF, WebP |
| OpenAI | gpt-4o, gpt-4-turbo | JPEG, PNG, GIF, WebP |
| Gemini | Gemini 1.5 and newer | JPEG, PNG, GIF, WebP, HEIC and more |
| OpenRouter | depends on the model | JPEG, PNG, GIF, WebP |

### ♿ Access (Zugang)

Settings for limited vision, motor difficulties and personal taste. Everything is saved and restored on the next start.

**Vision**

| Setting | Effect |
|---------|--------|
| UI font size (8 to 24 pt) | Changes all labels live |
| Editor font size (8 to 24 pt) | Changes the code font |
| High contrast | White on black for the whole interface, overrides the theme |
| Icons with text | Toolbar buttons show emoji and name instead of the emoji alone |

**Motor**

| Setting | Effect |
|---------|--------|
| Button size | Normal, large or extra large (26, 34 or 42 px high) |
| Keyboard mode | Alt+1 to Alt+0 open the visible panels in toolbar order. The tooltip shows the key |
| Simple view | Hides the less common panels from the toolbar |

**Plain language**

| Setting | Effect |
|---------|--------|
| AI answers in plain language | Short sentences, no jargon |
| Explain technical terms | The AI explains each term right after using it |
| Shorter AI answers | Compact answers without long explanations |

**General**

| Setting | Effect |
|---------|--------|
| Tooltips always visible | Tooltips appear immediately |
| Reduce animations | Button highlights last 0.3 s instead of 1.8 s |

### ❓ Help (Hilfe)

The built-in documentation in German, covering all panels, workflows, shortcuts and known limitations. The search field filters the sections as you type and opens the ones that match.

---

[← Prev: The user interface](oberflaeche.md) | [Home](../README.md) | [Next: Feature overview →](feature-overview.md)
