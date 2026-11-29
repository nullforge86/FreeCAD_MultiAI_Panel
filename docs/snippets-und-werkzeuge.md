[← Prev: Macros from a description](makro-generator.md) | [Home](../README.md) | [Next: Macro library →](makro-bibliothek.md)

# Snippets, API hints & direct tools

Three helpers for writing FreeCAD code without looking everything up. Snippets and API hints live in the 🧩 panel, the direct tools in 🧰 Tools & Library → 🛠 AI tools. How the panels are operated is described on [Panels in detail](panels.md#-snippets--api).

## Snippets

Ready-made code pieces, sorted by topic:

| Category | Contents |
|----------|----------|
| 📄 Document | Create, open and save documents, query objects |
| 🔷 Part | Box, cylinder, Booleans, placement, shape operations |
| 📐 Sketcher | Sketches, constraints, geometry |
| 🕸 Mesh | Import, export, conversion |
| 📏 Draft | Lines, circles, dimensions |
| 🧩 PartDesign | Body, feature chain, pad, pocket |

Your own snippets appear under ⭐ My snippets, and online snippets come straight from the FreeCAD repository on GitHub. In the AI input, typing `/` opens a filterable list of all snippets.

## API hints

A searchable offline reference for:

- `App.*`: documents, objects, settings
- `Part.*`: shapes, operations, geometry
- `Sketcher.*`: constraints, geometry
- `Mesh.*`: import, export, processing
- `Draft.*`: 2D operations
- `Placement`, `Vector`, `Rotation`
- `Gui.*` and `FreeCADGui.*`: view, selection

## Direct tools

FreeCAD operations that you fill in like a form. Useful for quick tests and for anyone who doesn't want to write code.

**Create primitive**

```
Type:      Box / Cylinder / Sphere / Cone / Torus
Size:      length / width / height / radius
Position:  X / Y / Z
→ the object appears in the active FreeCAD document
```

**Boolean operation**

```
Type:  Cut / Fuse / Common
Base:  name of the base object
Tool:  name of the tool object
→ the result object is created
```

**Set placement**

```
Object:    name of the object
Position:  X / Y / Z
Rotation:  axis (X/Y/Z) and angle
→ the object is moved
```

Further tools list the objects in the document, run free Python code, and read or search the project folder.

Every tool that changes the document runs inside a FreeCAD undo transaction, so it can be undone with Ctrl+Z.

---

[← Prev: Macros from a description](makro-generator.md) | [Home](../README.md) | [Next: Macro library →](makro-bibliothek.md)
