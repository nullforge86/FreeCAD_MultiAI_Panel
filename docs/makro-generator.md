[← Prev: Setting up AI providers](setting-up-ai-providers.md) | [Home](../README.md) | [Next: Snippets, API hints & tools →](snippets-und-werkzeuge.md)

# Macros from a description (FC11 to FC14)

Four presets turn a plain description into a FreeCAD macro. They differ in how much they expect from the model, which is why not all of them work with local models.

| Preset | Produces | Ollama |
|--------|----------|--------|
| FC11 · Makro aus Beschreibung | A complete Part workbench macro | yes |
| FC12 · PartDesign aus Beschreibung | A parametric PartDesign macro | no |
| FC13 · Schrittweise aufbauen | The next block for existing code | no |
| FC14 · Objekt-Befehle (lokal) | A macro from simple Part commands | yes, recommended |

The prompt rules behind these presets can be viewed and changed in ⚙ Settings with **📝 FC11–FC14 Prompt-Regeln bearbeiten …**.

## FC11: macro from a description

1. Choose the preset FC11.
2. Describe the part in the AI input, for example "a bracket for a 20 mm pipe".
3. 🤖 Ask.
4. You get a complete macro built from Part primitives, Boolean operations and placements.
5. Read it, then ✅ Replace or 👁 Preview.

FC11 works with every provider, Ollama included. The generated code goes through an automatic correction step that fixes the mistakes local models make most often. The [Ollama field report](OLLAMA_ERFAHRUNGEN.md#the-three-safety-net-files) explains how.

## FC12: PartDesign from a description

Same procedure, but the result is a parametric PartDesign macro: body, sketch, constraints, pad or pocket.

Local models get sketches and constraints wrong so often that FC12 is blocked for Ollama. Use Claude, GPT-4o, GitHub Copilot or OpenRouter.

## FC13: build step by step

1. Open the existing macro in the editor.
2. Choose FC13 and describe the next step, for example "add a hole with 5 mm radius at the top".
3. 🤖 Ask.
4. Only the new block is generated. Your existing code stays as it is.
5. ➕ Insert appends it.

FC13 is also blocked for Ollama. Recommended are Claude, GPT-4o, Groq (llama-3.3-70b) or the Llama API.

The reason is that the model has to understand what already exists and continue from there. Small local models with 7 to 8 billion parameters don't manage that reliably. They create a new document with `App.newDocument()` instead of using `App.ActiveDocument`, define variables a second time under new names, and with llama3's 8,192-token window they lose track of longer macros altogether. For simple parts with Ollama, FC11 is the better choice.

## FC14: object commands

FC14 only uses Box, Cylinder, Sphere, Cut and Fuse. No PartDesign, no sketches, no dialogs. That small vocabulary is what local models handle best.

FC14 also uses JSON tool calling: instead of writing Python, the model returns structured commands such as `box` or `cut`, and the editor turns them into Python code. With Ollama this runs over Ollama's tool interface, which forces the model into the JSON format. With cloud providers the same commands are requested through the prompt. The system prompt template "🤖 FreeCAD AI FC14 JSON Tools" in ⚙ Settings is made for this.

## Extra knowledge added automatically

### Skills

If an FC11 description mentions metric sizes (M3, M6 …), holes, counterbores or countersinks, or uses the German words Schraube, Gewinde or Loch, the table from `data/skills/fastener-hole.md` is added to the prompt. It covers clearance holes, tap drill holes and counterbores from M2 to M12, so the AI works with real dimensions instead of guessing.

### AGENTS.md

An `AGENTS.md` file holds instructions that apply to a whole project. For FC11 the editor looks for it next to the open file. If no file is open, it looks in your home folder. Its content is added to the prompt. Example:

```
All dimensions in mm. Default material: aluminium.
```

## Better results with Ollama: technical language first

Local models produce noticeably more reliable code from precise FreeCAD terms than from everyday language. The 🤝 Assist. tab in the ♿ panel has a **🔤 technical language mode** for exactly this:

1. Switch on 🔤 technical language mode.
2. Enter your description, for example "sphere 30 mm radius, cylinder 10 mm radius 60 mm high, cut through the centre".
3. The assistant answers with:

   ```
   Part::Sphere Radius=30 mm, centre at origin.
   Part::Cylinder Radius=10 mm, Height=60 mm, Placement.Base=App.Vector(0, 0, -30).
   Part::Cut: Base=sphere, Tool=cylinder.
   ```

4. Check and correct it if needed, then paste it into FC11.

Splitting the work this way gives the model one clear task per step, which it handles far better than doing both at once.

---

[← Prev: Setting up AI providers](setting-up-ai-providers.md) | [Home](../README.md) | [Next: Snippets, API hints & tools →](snippets-und-werkzeuge.md)
