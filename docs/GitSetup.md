# Налаштування Git

**Українська** · [English](GitSetup.en.md)

[← Назад до посібника](Guide.md)

Git зберігає історію вашого коду й дає змогу команді працювати над одним
проєктом. GitHub — це сайт, який зберігає Git-репозиторії онлайн.

---

## 1. Встановлення Git

### Windows

Оберіть **один** варіант.

**Варіант A: інсталятор (найпростіше).** Завантажте *Git for Windows* з
<https://git-scm.com/download/win> і запустіть. Стандартні налаштування
підходять. На цих екранах оберіть:

- **Default editor:** *Use Visual Studio Code as Git's default editor*
  (або Notepad, якщо VS Code ще немає). Не залишайте Vim, якщо не вмієте
  ним користуватися.
- **Initial branch name:** *Override… →* `main`.
- **PATH:** *Git from the command line and also from 3rd-party
  software* (рекомендовано).
- **Line endings:** *Checkout Windows-style, commit Unix-style*.

**Варіант B: winget** (у PowerShell):

```powershell
winget install --id Git.Git -e --source winget
```

Інсталятор також додає **Git Bash** — термінал, який розуміє команди
macOS / Linux з [Terminal.md](Terminal.md).

### macOS

Оберіть **один** варіант.

**Варіант A: Xcode Command Line Tools.** Він також встановлює компілятор
C++ (`clang++` / `g++`), потрібний для прикладів на C++.

```bash
xcode-select --install
```

**Варіант B: Homebrew** (новіша версія Git). Встановіть Homebrew з
<https://brew.sh>, потім виконайте:

```bash
brew install git
```

### Linux / Unix

Скористайтеся менеджером пакетів вашого дистрибутива:

| Дистрибутив | Команда |
|-------------|---------|
| Ubuntu, Debian, Mint | `sudo apt update && sudo apt install git` |
| Fedora | `sudo dnf install git` |
| Arch, Manjaro | `sudo pacman -S git` |
| openSUSE | `sudo zypper install git` |
| FreeBSD | `sudo pkg install git` |

### Перевірка

```bash
git --version
# git version 2.x.x
```

---

## 2. Скажіть Git, хто ви

Git записує ваше ім'я та email у кожен коміт. Використовуйте **той самий
email, що й в акаунті GitHub**. Ці команди виконуються один раз на
комп'ютері.

```bash
git config --global user.name  "Ваше Ім'я"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.quotepath false     # правильно показувати назви файлів кирилицею
git config --global pull.rebase false        # "git pull" робить merge (найпростіше для початківців)
```

Закінчення рядків (оберіть рядок для своєї ОС):

```bash
git config --global core.autocrlf true    # Windows
git config --global core.autocrlf input   # macOS / Linux
```

VS Code як редактор для повідомлень комітів (необов'язково):

```bash
git config --global core.editor "code --wait"     # або: "cursor --wait"
```

Перевірте результат:

```bash
git config --global --list
```

---

## 3. Створення акаунта GitHub

1. Зареєструйтеся на <https://github.com>.
2. Увімкніть двофакторну автентифікацію: *Settings → Password and
   authentication*.
3. Студенти можуть безкоштовно отримати додаткові можливості з
   [GitHub Student Developer Pack](https://education.github.com/pack).

---

## 4. Підключення до GitHub

GitHub не приймає пароль від акаунта в терміналі. Використайте **один**
із цих способів.

### Варіант A: GitHub CLI (найпростіше)

Встановіть GitHub CLI (`gh`):

| ОС | Команда |
|----|---------|
| Windows | `winget install --id GitHub.cli` |
| macOS | `brew install gh` |
| Linux | див. <https://github.com/cli/cli#installation> |

Потім увійдіть і виконуйте кроки на екрані. Оберіть **HTTPS** і
*Login with a web browser*:

```bash
gh auth login
```

### Варіант B: SSH-ключ

1. Створіть ключ. На кожне запитання натискайте Enter, щоб прийняти
   стандартні значення:

   ```bash
   ssh-keygen -t ed25519 -C "you@example.com"
   ```

2. Виведіть **публічний** ключ і скопіюйте його повністю:

   ```bash
   cat ~/.ssh/id_ed25519.pub          # macOS / Linux / Git Bash
   type $env:USERPROFILE\.ssh\id_ed25519.pub   # Windows PowerShell
   ```

3. На GitHub: *Settings → SSH and GPG keys → New SSH key*. Вставте ключ
   і збережіть.
4. Перевірте з'єднання:

   ```bash
   ssh -T git@github.com
   # Hi <username>! You've successfully authenticated...
   ```

> Нікому не передавайте **приватний** ключ (файл без `.pub`).

---

## 5. Перші кроки з Git

```bash
git clone <URL репозиторію>         # завантажити репозиторій
cd <папка>
git status                          # що змінилося
git switch -c my-branch             # створити гілку й перейти на неї
git add .                           # додати всі зміни до коміту
git commit -m "Розв'язок розділу 05" # зберегти знімок
git push -u origin my-branch        # надіслати гілку на GitHub
git pull                            # отримати останні зміни
```

Більше команд — у [Terminal.md → Git](Terminal.md#git). Командна робота
(гілки, pull request, code review) описана в
[The Development Flow Game](../projects/00-dev-flow.md).
