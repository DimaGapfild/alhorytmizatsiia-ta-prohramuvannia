# IDE Setup

[Українська](IDESetup.md) · **English**

[← Back to the Guide](Guide.en.md)

Pick **one** editor. All three work for the course.

| Editor | Good for | Price |
|--------|----------|-------|
| **VS Code** | all three languages in one light editor | free |
| **Cursor** | VS Code with a built-in AI assistant | free plan + paid plans |
| **JetBrains IDEs** (PyCharm, WebStorm, CLion) | strong code analysis and debugger, one IDE per language | free for students and for non-commercial use |

> Use AI assistants only as your instructor allows. You must be able to
> explain every line of code you submit.

---

## 0. Install the Language Tools First

An editor does not run code by itself. It needs the language tools.

| Tool | Windows | macOS | Linux (Ubuntu / Debian) |
|------|---------|-------|-------------------------|
| **Python 3** | Installer from <https://www.python.org/downloads/>, check **"Add python.exe to PATH"**. Or: `winget install Python.Python.3.13` | `brew install python` | `sudo apt install python3 python3-pip python3-venv` |
| **Node.js (LTS)** | `winget install OpenJS.NodeJS.LTS` | `brew install node` | `sudo apt install nodejs npm` |
| **C++ compiler** | Install [MSYS2](https://www.msys2.org), then in the *MSYS2 UCRT64* terminal: `pacman -S mingw-w64-ucrt-x86_64-gcc`. Add `C:\msys64\ucrt64\bin` to `PATH`. | `xcode-select --install` | `sudo apt install build-essential` |

Check: `python3 --version`, `node --version`, `g++ --version`
(see [Guide.en.md](Guide.en.md#check-that-everything-works)).

---

## 1. VS Code

### Install

| OS | How |
|----|-----|
| Windows | <https://code.visualstudio.com> or `winget install Microsoft.VisualStudioCode`. In the installer, check **"Add to PATH"** and **"Open with Code"**. |
| macOS | <https://code.visualstudio.com> or `brew install --cask visual-studio-code`. Then press `Cmd+Shift+P` → **Shell Command: Install 'code' command in PATH**. |
| Linux | `.deb` / `.rpm` package from <https://code.visualstudio.com>, or `sudo snap install code --classic` |

### Set up

1. Open the course folder: **File → Open Folder…** (or type `code .`
   in the terminal inside the folder).
2. Select the Python interpreter: `Ctrl+Shift+P` (macOS `Cmd+Shift+P`)
   → **Python: Select Interpreter** → choose Python 3.
3. Open the built-in terminal: **View → Terminal** (`` Ctrl+` ``).
4. Useful settings (**File → Preferences → Settings**, macOS
   **Code → Settings**): *Auto Save* → `afterDelay`, *Format On Save* → on.

### Recommended extensions

| Extension | ID | For |
|-----------|----|-----|
| Python | `ms-python.python` | run, debug, lint Python (installs Pylance and the debugger too) |
| C/C++ | `ms-vscode.cpptools` | C++ IntelliSense and debugging |
| Code Runner | `formulahendry.code-runner` | run the current file with one click |
| ESLint | `dbaeumer.vscode-eslint` | find mistakes in JavaScript |
| Prettier | `esbenp.prettier-vscode` | format JavaScript / JSON / Markdown |
| Markdown All in One | `yzhang.markdown-all-in-one` | read and write the course `.md` files |
| GitLens | `eamodio.gitlens` | see who changed each line and when |

---

## 2. Cursor

Cursor is built on VS Code, so the menus, shortcuts and settings above
work the same way.

### Install

| OS | How |
|----|-----|
| Windows | <https://cursor.com/downloads> or `winget install Anysphere.Cursor` |
| macOS | <https://cursor.com/downloads> or `brew install --cask cursor` |
| Linux | `.AppImage` / `.deb` / `.rpm` from <https://cursor.com/downloads> |

### Set up

1. On first launch, Cursor offers to **import VS Code settings and
   extensions**. Accept if you already use VS Code.
2. Install the `cursor` terminal command: `Cmd/Ctrl+Shift+P` →
   **Shell Command: Install 'cursor' command in PATH**.
3. Open the course folder and select the Python interpreter, as in VS
   Code (step 1.2 above).

### Extensions

Cursor uses the **Open VSX** extension store, not the Microsoft store.
Most extensions from the table above are there. A few Microsoft
extensions (for example Pylance and C/C++) are not; Cursor installs its
own replacements, or you can use **clangd**
(`llvm-vs-code-extensions.vscode-clangd`) for C++.

---

## 3. JetBrains IDEs (PyCharm, WebStorm, CLion)

JetBrains makes one IDE per language:

| IDE | Language | Licence for the course |
|-----|----------|------------------------|
| **PyCharm** | Python | free core features; full version free for students |
| **WebStorm** | JavaScript | free for non-commercial use |
| **CLion** | C++ | free for non-commercial use |

Students can get all JetBrains IDEs for free with an
[educational licence](https://www.jetbrains.com/community/education/#students)
(use your university email).

### Install

The easiest way is the **JetBrains Toolbox App**
(<https://www.jetbrains.com/toolbox-app/>). It installs and updates
every IDE. You can also install one IDE directly:

| OS | Example |
|----|---------|
| Windows | `winget install JetBrains.PyCharm.Community` / `JetBrains.WebStorm` / `JetBrains.CLion`, or the installer from jetbrains.com |
| macOS | `brew install --cask pycharm` / `webstorm` / `clion` |
| Linux | Toolbox App, or `sudo snap install pycharm-community --classic` (also `webstorm`, `clion`) |

### Set up

1. **Open** the course folder (*File → Open…*).
2. Choose the language tool:
   - **PyCharm:** *Settings → Project → Python Interpreter → Add
     Interpreter* → *System Interpreter* (or a new virtual environment).
   - **WebStorm:** *Settings → Languages & Frameworks → Node.js* →
     choose the Node interpreter.
   - **CLion:** *Settings → Build, Execution, Deployment → Toolchains*.
     On Windows, add **MinGW** and point it to `C:\msys64\ucrt64`.
3. Run a file: right-click it → **Run**, or press `Shift+F10`
   (macOS `Ctrl+R`).
4. The built-in terminal: **View → Tool Windows → Terminal**
   (`Alt+F12`, macOS `Option+F12`).

> *Settings* is **File → Settings** on Windows / Linux
> (`Ctrl+Alt+S`) and **PyCharm/WebStorm/CLion → Settings** on macOS
> (`Cmd+,`).

---

## 4. How to Add Extensions (Plugins)

### VS Code and Cursor

**From the editor:**

1. Open the **Extensions** view: click the four-squares icon on the
   left, or press `Ctrl+Shift+X` (macOS `Cmd+Shift+X`).
2. Type the name or the ID (for example `ms-python.python`).
3. Check the publisher (a blue check mark means a verified publisher),
   then click **Install**.

**From the terminal:**

```bash
code --install-extension ms-python.python      # VS Code
cursor --install-extension ms-python.python    # Cursor
code --list-extensions                         # what is installed
```

To remove or turn off an extension, click the gear icon next to it
→ **Uninstall** or **Disable**.

### JetBrains IDEs

1. Open **Settings → Plugins** (`Ctrl+Alt+S`, macOS `Cmd+,`).
2. Open the **Marketplace** tab and search for a plugin.
3. Click **Install**, then **Restart IDE** if asked.

The **Installed** tab lists your plugins; you can turn each one off
there. Useful plugins: *Rainbow Brackets*, *Key Promoter X* (teaches
shortcuts), *.ignore*.
