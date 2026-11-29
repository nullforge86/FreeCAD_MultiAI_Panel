[← Prev: Quick start](quick-start.md) | [Home](../README.md) | [Next: First start →](erststart.md)

# Requirements & installation

## What you need

- FreeCAD 0.21 or newer
- Python 3.10 or newer (normally the one bundled with FreeCAD)
- The Python package `requests`

Without `requests` the editor still starts, but every AI feature stays switched off.

## Python packages

Required:

```bash
pip install requests
```

Optional, each one unlocks a specific feature:

```bash
pip install jedi            # autocompletion in the editor
pip install autopep8        # the autopep8 formatting button
pip install pyspellchecker  # spell checking in the Helper tab
```

Or everything in one go:

```bash
pip install requests jedi autopep8 pyspellchecker
```

Voice control needs its own packages. They are listed on the [voice control](sprachsteuerung.md) page.

### Installing into the right Python

The packages have to land in the Python that FreeCAD uses. With a normal system installation that is usually your system Python. Flatpak and AppImage bring their own.

**Flatpak:** run pip through FreeCAD's embedded Python.

```bash
flatpak run --command=python3 org.freecad.FreeCAD -m pip install requests jedi autopep8 pyspellchecker
```

Packages that depend on C libraries often fail inside the Flatpak sandbox. That is why spell checking uses the pure Python `pyspellchecker`.

**AppImage:** the bundled Python is inside the image. One way to reach it is to extract the AppImage (`./FreeCAD.AppImage --appimage-extract`) and call the Python in `squashfs-root`. After installing, restart FreeCAD.

## Installing the workbench

1. Clone the repository or download it as a ZIP and unpack it.
2. Rename the folder to `FreeCAD_MultiAI_Panel`. Spaces or a suffix like `-main` will stop FreeCAD from loading it.
3. Place the folder (or a symbolic link to it) in FreeCAD's `Mod` folder.

### Finding the Mod folder

The location depends on the operating system and on the FreeCAD version. The most reliable way is to ask FreeCAD. Open the Python console (View → Panels → Python console) and enter:

```python
import FreeCAD; print(FreeCAD.getUserAppDataDir())
```

The `Mod` folder sits inside the printed path. If it does not exist yet, create it.

Typical locations:

| System | Mod folder |
|--------|------------|
| Linux, FreeCAD 1.1 | `~/.local/share/FreeCAD/v1-1/Mod` |
| Linux, older versions | `~/.local/share/FreeCAD/Mod` |
| Linux, Flatpak | `~/.var/app/org.freecad.FreeCAD/data/FreeCAD/v1-1/Mod` |
| Windows | `%APPDATA%\FreeCAD\Mod` (newer versions add a version folder such as `v1-1`) |
| macOS | `~/Library/Application Support/FreeCAD/Mod` (older versions: `~/Library/Preferences/FreeCAD/Mod`) |

Many older guides do not know about the version folder `v1-1`. If FreeCAD does not show the workbench, that is the first thing to check.

On Linux a symbolic link keeps the repository where it is:

```bash
mkdir -p ~/.local/share/FreeCAD/v1-1/Mod
ln -s /path/to/FreeCAD_MultiAI_Panel ~/.local/share/FreeCAD/v1-1/Mod/FreeCAD_MultiAI_Panel
```

### Flatpak: workbench does not load

The sandbox may block access to the folder the link points to. Give FreeCAD access to your home folder:

```bash
flatpak override --user --filesystem=home org.freecad.FreeCAD
```

---

[← Prev: Quick start](quick-start.md) | [Home](../README.md) | [Next: First start →](erststart.md)
