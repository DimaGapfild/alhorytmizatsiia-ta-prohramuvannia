# Terminal Basics

[Українська](Terminal.md) · **English**

[← Back to the Guide](Guide.en.md)

The terminal (command line) lets you control the computer by typing
commands. In this course you use it to run programs and to work with
Git.

| OS | Which terminal to open |
|----|------------------------|
| Windows | **PowerShell** or **Git Bash** (comes with Git). Also **Windows Terminal**. |
| macOS | **Terminal** (`Cmd+Space` → type *Terminal*) |
| Linux | **Terminal** (`Ctrl+Alt+T` on most systems) |

Every editor from [IDESetup.en.md](IDESetup.en.md) also has a built-in
terminal. Use it: it opens in the project folder.

---

## Moving Around and Files

The middle column works in macOS, Linux, Git Bash and PowerShell. The
last column shows the classic Windows `cmd` command where it is
different.

| Task | macOS / Linux / Git Bash / PowerShell | Windows `cmd` |
|------|---------------------------------------|---------------|
| Show the current folder | `pwd` | `cd` |
| List files | `ls` (all, with details: `ls -la`) | `dir` |
| Go into a folder | `cd folder-name` | same |
| Go up one level | `cd ..` | same |
| Go to your home folder | `cd ~` | `cd %USERPROFILE%` |
| Create a folder | `mkdir new-folder` | same |
| Create an empty file | `touch file.py` (PowerShell: `ni file.py`) | `type nul > file.py` |
| Show a file | `cat file.py` | `type file.py` |
| Copy | `cp a.py b.py` (folder: `cp -r src dst`) | `copy a.py b.py` |
| Move or rename | `mv old.py new.py` | `move old.py new.py` |
| Delete a file | `rm file.py` | `del file.py` |
| Delete a folder | `rm -r folder` | `rmdir /s folder` |
| Clear the screen | `clear` (or `Ctrl+L`) | `cls` |
| Open the folder in the editor | `code .` / `cursor .` | same |

> `rm` deletes **without** a trash bin. Check the name before you press
> Enter.

Names with spaces need quotes: `cd "Алгоритмізація та програмування"`.

---

## Running Programs

| Language | Command |
|----------|---------|
| Python | `python3 main.py` (Windows: `python main.py` or `py main.py`) |
| Python, interactive mode | `python3` — exit with `exit()` |
| JavaScript | `node main.js` |
| C++ (compile, then run) | `g++ -std=c++20 -Wall main.cpp -o main` then `./main` (Windows: `.\main.exe`) |

Send input from a file and save output to a file:

```bash
python3 main.py < input.txt > output.txt
node main.js < input.txt > output.txt
```

### Node.js and npm

| Task | Command |
|------|---------|
| Run a file | `node main.js` |
| Interactive mode (REPL) | `node` — exit with `.exit` or `Ctrl+D` (Windows: `Ctrl+C` twice) |
| Run one line of code | `node -e "console.log(2 + 3)"` |
| Rerun the file on every save | `node --watch main.js` |
| Pass arguments to the program | `node main.js 5 10` (read them from `process.argv.slice(2)`) |
| Start a project (creates `package.json`) | `npm init -y` |
| Install all packages from `package.json` | `npm install` |
| Add a package | `npm install <name>` (for development only: `npm install -D <name>`) |
| Remove a package | `npm uninstall <name>` |
| Run a script from `package.json` | `npm run <script>` (for example `npm run test`, or `npm test` for short) |
| Run a tool without installing it | `npx <tool>` (for example `npx eslint main.js`) |
| Show the versions | `node --version`, `npm --version` |

> `npm install` creates the `node_modules` folder. Do not commit it:
> add `node_modules/` to `.gitignore`.

---

## Git

| Task | Command |
|------|---------|
| Download a repository | `git clone <URL>` |
| What has changed | `git status` |
| Show the exact changes | `git diff` |
| Stage files for a commit | `git add file.py` (all: `git add .`) |
| Save a commit | `git commit -m "Short message"` |
| Send commits to GitHub | `git push` |
| Get the latest changes | `git pull` |
| Create a branch and switch to it | `git switch -c branch-name` |
| Switch to an existing branch | `git switch main` |
| List branches | `git branch` |
| Short history | `git log --oneline` |
| Undo changes in a file (not committed yet) | `git restore file.py` |

Setup and login are in [GitSetup.en.md](GitSetup.en.md).

---

## Useful Keys

| Key | What it does |
|-----|--------------|
| `Tab` | complete a file or folder name |
| `↑` / `↓` | previous / next command |
| `Ctrl+C` | stop the running program |
| `Ctrl+L` | clear the screen |
| `q` | exit `git log`, `git diff` and other long outputs |
| `Ctrl+R` | search earlier commands (macOS / Linux / Git Bash) |

Get help for a command: `git help commit`, `man ls` (macOS / Linux),
`Get-Help ls` (PowerShell), `command --help`.
