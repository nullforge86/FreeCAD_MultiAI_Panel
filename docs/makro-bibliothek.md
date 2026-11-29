[← Prev: Snippets, API hints & tools](snippets-und-werkzeuge.md) | [Home](../README.md) | [Next: Error panel & backups →](fehler-und-backup.md)

# Macro library

The library collects macros you want to keep and reuse, independent of where the files are stored. You find it in 🧰 Tools & Library → 📚 Library.

## Adding a macro

Open the macro in the editor and click **📚 Save** in the Actions panel. A dialog asks for:

- **Name** (required)
- **Description**
- **Tags**, separated by commas, for example `Box, Boolean, PartDesign`
- **🤖 AI-generated**, a checkbox to mark code that came from the AI

To save the current AI response directly, use **🤖📚 AI→Lib**. The AI flag is set automatically.

Entries are stored in FreeCAD's settings and survive restarts.

## Finding a macro

The list shows name, date, how often the macro was run, the AI flag and a code preview. The search field filters by name, description and tags.

## What you can do with an entry

| Button | What it does |
|--------|--------------|
| ▶ Run | Runs the macro in FreeCAD and increases its run counter |
| 📥 Open in editor | Loads it into the current or a new editor tab |
| 🗑 Delete | Removes it after asking |

---

[← Prev: Snippets, API hints & tools](snippets-und-werkzeuge.md) | [Home](../README.md) | [Next: Error panel & backups →](fehler-und-backup.md)
