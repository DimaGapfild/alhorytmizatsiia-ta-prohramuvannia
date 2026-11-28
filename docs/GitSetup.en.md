# Git Setup

[Українська](GitSetup.md) · **English**

[← Back to the Guide](Guide.en.md)

Git saves the history of your code and lets a team work on one project.
GitHub is a website that stores Git repositories online.

---

## 1. Install Git

### Windows

Choose **one** option.

**Option A: installer (easiest).** Download *Git for Windows* from
<https://git-scm.com/download/win> and run it. The default options are
fine. On these screens, choose:

- **Default editor:** *Use Visual Studio Code as Git's default editor*
  (or Notepad, if you have no VS Code yet). Do not keep Vim unless you
  know how to use it.
- **Initial branch name:** *Override… →* `main`.
- **PATH:** *Git from the command line and also from 3rd-party
  software* (recommended).
- **Line endings:** *Checkout Windows-style, commit Unix-style*.

**Option B: winget** (in PowerShell):

```powershell
winget install --id Git.Git -e --source winget
```

The installer also adds **Git Bash**, a terminal that understands the
macOS / Linux commands from [Terminal.en.md](Terminal.en.md).

### macOS

Choose **one** option.

**Option A: Xcode Command Line Tools.** This also installs a C++
compiler (`clang++` / `g++`), which you need for the C++ examples.

```bash
xcode-select --install
```

**Option B: Homebrew** (gives a newer Git version). Install Homebrew
from <https://brew.sh>, then run:

```bash
brew install git
```

### Linux / Unix

Use your distribution's package manager:

| Distribution | Command |
|--------------|---------|
| Ubuntu, Debian, Mint | `sudo apt update && sudo apt install git` |
| Fedora | `sudo dnf install git` |
| Arch, Manjaro | `sudo pacman -S git` |
| openSUSE | `sudo zypper install git` |
| FreeBSD | `sudo pkg install git` |

### Check

```bash
git --version
# git version 2.x.x
```

---

## 2. Tell Git Who You Are

Git writes your name and email into every commit. Use the **same email
as your GitHub account**. You run these commands once per computer.

```bash
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.quotepath false     # show Cyrillic file names correctly
git config --global pull.rebase false        # "git pull" merges (simplest for beginners)
```

Line endings (choose the line for your OS):

```bash
git config --global core.autocrlf true    # Windows
git config --global core.autocrlf input   # macOS / Linux
```

Use VS Code as the editor for commit messages (optional):

```bash
git config --global core.editor "code --wait"     # or: "cursor --wait"
```

Check the result:

```bash
git config --global --list
```

---

## 3. Create a GitHub Account

1. Sign up at <https://github.com>.
2. Turn on two-factor authentication: *Settings → Password and
   authentication*.
3. Students can get free extra features with the
   [GitHub Student Developer Pack](https://education.github.com/pack).

---

## 4. Connect to GitHub

GitHub does not accept your account password in the terminal. Use
**one** of these methods.

### Option A: GitHub CLI (easiest)

Install the GitHub CLI (`gh`):

| OS | Command |
|----|---------|
| Windows | `winget install --id GitHub.cli` |
| macOS | `brew install gh` |
| Linux | see <https://github.com/cli/cli#installation> |

Then log in and follow the steps on the screen. Choose **HTTPS** and
*Login with a web browser*:

```bash
gh auth login
```

### Option B: SSH key

1. Create a key. Press Enter at every question to accept the defaults:

   ```bash
   ssh-keygen -t ed25519 -C "you@example.com"
   ```

2. Print the **public** key and copy all of it:

   ```bash
   cat ~/.ssh/id_ed25519.pub          # macOS / Linux / Git Bash
   type $env:USERPROFILE\.ssh\id_ed25519.pub   # Windows PowerShell
   ```

3. On GitHub: *Settings → SSH and GPG keys → New SSH key*. Paste the
   key and save.
4. Test the connection:

   ```bash
   ssh -T git@github.com
   # Hi <username>! You've successfully authenticated...
   ```

> Never share the **private** key (the file without `.pub`).

---

## 5. First Steps with Git

```bash
git clone <repository URL>        # download a repository
cd <folder>
git status                        # what has changed
git switch -c my-branch           # create a branch and move to it
git add .                         # stage all changes
git commit -m "Solve chapter 05"  # save a snapshot
git push -u origin my-branch      # send the branch to GitHub
git pull                          # get the latest changes
```

More commands are in [Terminal.en.md → Git](Terminal.en.md#git). The team
workflow (branches, pull requests, code review) is described in
[The Development Flow Game](../projects/00-dev-flow.md).
