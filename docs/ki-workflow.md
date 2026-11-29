[← Prev: Voice control](sprachsteuerung.md) | [Home](../README.md) | [Next: Setting up AI providers →](setting-up-ai-providers.md)

# AI workflow & presets

This page shows the typical ways of working with the AI, from a quick question to giving it a whole project. The second half lists all presets.

## Improving a piece of code

The most common case: you have code and want the AI to check, explain or improve part of it.

1. Select the block in the editor.
2. **📥 Load** copies it into the AI input.
3. Choose a preset in ⚙ Settings, for example "Fehler finden & erklären", or type your own question into the ❓ field.
4. **🤖 Ask.** The answer streams into the AI panel.
5. **🔍 Mark** highlights the original block in the editor.
6. **✅ Replace** puts the answer in its place. A backup is created first.

If you want to keep the original and add the new code below it, use **➕ Insert** instead of ✅ Replace.

To stop a request while it streams, click **⏹ Stop** (the 🤖 Ask button changes into it) or press Ctrl+Shift+K again. Whatever has arrived so far is kept.

**🔎 Analyse** skips the selection and explains the whole file at once.

## Plan mode: look before you replace

For code you don't want to lose by accident, switch on **🔍 Plan** in the Actions panel before asking. When you then click ✅ Replace, a dialog shows the new code first. ✅ Run applies it, ❌ Cancel leaves everything as it was and creates no backup.

## Auto-insert

In ⚙ Settings → Auto-insert you can have every answer inserted automatically as soon as streaming ends. That is handy for quick iterations. For anything important, leave it off and read the answer first, or use plan mode.

## Running code

| Key | What happens |
|-----|--------------|
| F5 | Saves and runs the whole macro in FreeCAD. The result appears in the FreeCAD window. The ⚠ Error panel only opens if something fails |
| F9 | Runs only the selected lines, or the current line. Useful for trying things step by step |

Pressing **F5** again during a run stops it at the next Python line. A FreeCAD operation that is already running in C++ cannot be interrupted, so the stop takes effect once it returns.

## 👁 Preview

**👁 Preview** in the Actions panel runs the AI response (or, if there is none, the editor code) in FreeCAD and opens an embedded 3D view as a tab in the editor. The tab has ▶ Run, 🔄 Refresh and ⊡ Fit. While a run is in progress, ▶ Run turns into ⏹ Stop.

The code really runs. Changes to the FreeCAD document are real. If it fails, the ⚠ Error panel opens with the error, ready to translate, explain or fix.

## Saving and loading sessions

💾 in the AI panel saves chat history, last answer, provider and model as a `.json` file. 📂 loads it again, so you can continue a conversation after restarting FreeCAD.

The chat history is kept between questions, which means follow-ups build on earlier answers. Past 5,000 characters, the oldest part is summarised automatically to keep requests small.

## Project folder as context

Normally the AI only sees the file you have open. For larger work you can hand it a whole project:

```
🤖 AI panel → ▶ 📌 Project context → 📁 Choose …
```

What gets sent is a map, not the source code: the folder tree plus every class and function in the Python files. That usually costs a few hundred tokens, no matter how big the project is. With Ollama only the folder tree is sent, so the small context window of local models is not used up.

When the AI needs the actual content of a file, it asks for it with a marker in its answer:

```
#DATEI: core/params.py     → this file is loaded
#SUCHE: Placement          → search results from the project are supplied
```

The editor fetches what was asked for and sends the request again with that content. This happens at most twice per question, with at most three files each time. While it runs, the status bar shows `📂 Lade nach …`. Because these are plain text markers and not a provider-specific tool interface, it works with all 19 providers, including local models without tool support.

You can run the same three lookups yourself in 🧰 Tools & Library → 🛠 AI tools (list project files, read project file, search project).

| Detail | Behaviour |
|--------|-----------|
| Checkbox "Projektübersicht … mitschicken" | Stops sending the map without forgetting the folder |
| ✕ | Removes the project folder |
| Skipped | `__pycache__`, `.git`, `node_modules`, `venv`, `build`, `dist`, files over 200 KB, binary files |
| Limits | 400 files and 12,000 characters per map |
| Access | Read-only, and never outside the chosen folder |

## System prompt templates

⚙ Settings → System prompt addition → 📋 loads a template into the field, where you can edit it. It is saved automatically. The templates are listed on the [panels page](panels.md#-settings-einst).

If your text starts with "You are", it replaces the built-in base prompt. Anything else is added to it.

---

# AI presets

A preset is a ready-made instruction that is sent along with your code. There are 41, chosen with the preset menu in ⚙ Settings. The five quick presets sit at the top, the other categories open as submenus. The menu uses German names, shown here as they appear.

If you type your own question into the ❓ field, it takes priority over the preset.

### ★ Schnell (quick)

| Preset | Purpose |
|--------|---------|
| Was macht dieser Code? | Explains what the code does |
| Fehler finden & erklären | Finds and explains bugs |
| Code verbessern | Improves the code |
| Zusammenfassung | Short summary |
| Einfach erklären | Explanation for beginners |

### 🔧 Code

Refactoring, Kommentieren (add comments), Performance, Bug-Hunt, SOLID-Refactoring, Sicherheit (security), Threading, Produktionsreife (production readiness).

### ⚡ FC: Performance

Performance-Analyse, Transaktionen prüfen (check transactions), Schleifen optimieren (optimise loops).

### 🧱 FreeCAD: Erstellen (create)

| Preset | Purpose |
|--------|---------|
| Makro erstellen, FC1 | Complete FreeCAD macro |
| Parametrisches Modell, FC2 | All dimensions as named constants |
| PartDesign Script | PartDesign based script |
| GUI-Dialog hinzufügen | Adds a dialog to a macro |
| FC3 · Part-Modell | Part workbench primitives and Booleans only |
| LOK1 · Code erklären | Code explanation tuned for local models |
| LOK2 · Fehler erklären | Error explanation tuned for local models |
| **FC11** · Makro aus Beschreibung | Macro from a plain description, works with every provider |
| **FC12** · PartDesign aus Beschreibung | Body, sketch and pad from a description. Not available with Ollama |
| **FC13** · Schrittweise aufbauen | Adds the next step to existing code. Not available with Ollama |
| **FC14** · Objekt-Befehle (lokal) | Simple Part commands only, suited to Ollama and JSON tool calling |

FC11 to FC14 have their own page: [Macros from a description](makro-generator.md).

### 🔍 FreeCAD: Analysieren (analyse)

Fehlersuche and FC7 (typical FreeCAD mistakes), Selektions-Makro and FC6 (work on the current selection), Mesh-Verarbeitung and FC4 (mesh import and export).

### 📦 FreeCAD: Erweitern (extend)

Workbench-Klasse, STEP/IGES Export and FC9, Batch-Verarbeitung and FC10 (process many files), Backup-Erweiterung.

### Working with Ollama

Local models do much better with structured input. Before using FC11 with Ollama, try the **🔤 technical language mode** in the 🤝 Assist. tab: it turns your description into precise FreeCAD terms, which you then paste into FC11. The [Ollama field report](OLLAMA_ERFAHRUNGEN.md) explains why.

---

[← Prev: Voice control](sprachsteuerung.md) | [Home](../README.md) | [Next: Setting up AI providers →](setting-up-ai-providers.md)
