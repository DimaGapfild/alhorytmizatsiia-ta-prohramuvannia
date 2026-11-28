# Getting Started Guide

[Українська](Guide.md) · **English**

This guide sets up a computer for the course. When you finish, you can
open the course in an editor, run Python / C++ / JavaScript examples,
and submit your work with Git.

---

## Steps

Do them in this order. Each step has its own page.

| # | Step | Page | Time |
|---|------|------|------|
| 1 | Install Git, set your name and email, connect to GitHub | [GitSetup.en.md](GitSetup.en.md) | 15 min |
| 2 | Install the language tools (Python, Node.js, a C++ compiler) and an editor: VS Code, Cursor or a JetBrains IDE | [IDESetup.en.md](IDESetup.en.md) | 20–30 min |
| 3 | Learn the basic terminal commands | [Terminal.en.md](Terminal.en.md) | 10 min |

---

## What You Need

| Tool | Why | Required |
|------|-----|----------|
| **Git** | download the course, save your work, team projects | yes |
| **GitHub account** | store your code online, open pull requests | yes |
| **Python 3** (3.10 or newer) | the main language of the course | yes |
| **Node.js** (LTS) | JavaScript examples | if you use JavaScript |
| **C++ compiler** (`g++` / `clang++`) | C++ examples | if you use C++ |
| **Editor / IDE** | write and debug code | yes: pick one |

---

## Check That Everything Works

Open a terminal and run each command. Each one should print a version
number and no error.

```bash
git --version
python3 --version     # on Windows: python --version  or  py --version
node --version
g++ --version
```

Then get the course and run a first program:

```bash
git clone <course repository URL>
cd <course folder>
python3 -c "print('Hello, course!')"
```

If a command says `command not found` (macOS / Linux) or `is not
recognized` (Windows), the tool is not installed or not on the `PATH`.
Install it again, then **close and reopen the terminal**.

---

## Common Problems

| Problem | Fix |
|---------|-----|
| A command still fails after you installed the tool | Close **all** terminals and the editor, then open them again. On Windows, log out or restart. |
| Windows opens the Microsoft Store when you type `python` | Install Python from python.org with **"Add python.exe to PATH"** checked, or turn off *App execution aliases* for Python in Settings. |
| `Permission denied (publickey)` on `git push` | The SSH key is not added to GitHub. See [GitSetup.en.md → Connect to GitHub](GitSetup.en.md#4-connect-to-github). |
| The editor does not find Python | Pick the interpreter by hand. See [IDESetup.en.md](IDESetup.en.md). |
| Cyrillic folder names show as `\320\220...` in `git status` | Run `git config --global core.quotepath false`. |
