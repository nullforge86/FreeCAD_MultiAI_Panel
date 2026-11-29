[← Prev: Macro library](makro-bibliothek.md) | [Home](../README.md) | [Next: Keyboard shortcuts →](keyboard-shortcuts.md)

# Error panel & backups

## The error panel

The ⚠ panel at the bottom of the window is one single field. Program output, runtime errors and the results of test runs all appear there, and the buttons above it act on whatever is currently shown.

| Button | In the app | What it does |
|--------|------------|--------------|
| 🧪 Test | Testen | Checks the syntax of the loaded AI code and runs it on trial. The run happens inside a FreeCAD transaction that is rolled back afterwards, so the document stays unchanged |
| 🔧 AI fix | KI korrigieren | Sends error and code to the AI and gets corrected code back. Up to three attempts, the remaining number is shown on the button |
| 🔍 Translate | Übersetzen | Replaces the English error message with a plain German explanation. The button then shows 🔙 Original and switches back |
| 🐛 AI explains | KI erklärt | The AI explains the error in detail. The answer appears in the 🤖 AI panel |
| 🗑 Clear | Leeren | Empties the field |

An example of what the translation does:

```
AttributeError: 'NoneType' object has no attribute 'Shape'

→ 🔍 Translate

❌ Object is None
»Shape« was called on None.
Possible causes: the function returns None instead of an object …
```

(The real text is in German. It is shown in English here so the example stays readable.)

The translator knows the common Python errors (AttributeError, TypeError, NameError, ImportError, SyntaxError, IndentationError, KeyError, IndexError and others) plus FreeCAD specific cases such as a missing active document, shape errors and constraint errors.

🐛 AI explains and 🔧 AI fix always send the original English message, even while the German translation is on screen. Models understand the original better.

A double-click on a line reference like `line 12` or `Zeile 12` jumps to that line in the editor.

### Where errors come from

- Runs with **F5** or **F9** and the **👁 Preview** put their runtime errors here and open the panel on their own.
- AI-generated code lands here so you can test it with 🧪 before it replaces your code.

The trial run only protects the FreeCAD document. If the code writes files or changes settings, those changes stay.

## Backups

Before every **✅ Replace**, the editor saves a copy of the file.

- Copies go into a `__backups__` folder next to the original file.
- Each copy gets a time stamp in its name.
- Up to three copies are kept per file. Older ones are deleted automatically.
- **↩ Backup** in the Actions panel loads the newest copy into the editor.

```
Macro folder/
├── my_script.py
└── __backups__/
    ├── my_script.py.20260615_201500.bak
    ├── my_script.py.20260615_202100.bak
    └── my_script.py.20260615_203000.bak
```

Backups need a saved file. If you close a tab with unsaved changes, the editor asks whether to save, discard or cancel.

---

[← Prev: Macro library](makro-bibliothek.md) | [Home](../README.md) | [Next: Keyboard shortcuts →](keyboard-shortcuts.md)
