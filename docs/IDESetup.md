# Налаштування IDE

**Українська** · [English](IDESetup.en.md)

[← Назад до посібника](Guide.md)

Оберіть **один** редактор. Для курсу підходять усі три.

| Редактор | Для чого добре | Ціна |
|----------|----------------|------|
| **VS Code** | усі три мови в одному легкому редакторі | безкоштовно |
| **Cursor** | VS Code із вбудованим AI-асистентом | безкоштовний план + платні плани |
| **IDE від JetBrains** (PyCharm, WebStorm, CLion) | потужний аналіз коду й налагоджувач, окрема IDE для кожної мови | безкоштовно для студентів і для некомерційного використання |

> Користуйтеся AI-асистентами лише так, як дозволяє викладач. Ви маєте
> вміти пояснити кожен рядок коду, який здаєте.

---

## 0. Спершу встановіть інструменти мов

Редактор сам по собі не запускає код. Йому потрібні інструменти мов.

| Інструмент | Windows | macOS | Linux (Ubuntu / Debian) |
|------------|---------|-------|-------------------------|
| **Python 3** | Інсталятор з <https://www.python.org/downloads/>, позначте **"Add python.exe to PATH"**. Або: `winget install Python.Python.3.13` | `brew install python` | `sudo apt install python3 python3-pip python3-venv` |
| **Node.js (LTS)** | `winget install OpenJS.NodeJS.LTS` | `brew install node` | `sudo apt install nodejs npm` |
| **Компілятор C++** | Встановіть [MSYS2](https://www.msys2.org), потім у терміналі *MSYS2 UCRT64*: `pacman -S mingw-w64-ucrt-x86_64-gcc`. Додайте `C:\msys64\ucrt64\bin` до `PATH`. | `xcode-select --install` | `sudo apt install build-essential` |

Перевірка: `python3 --version`, `node --version`, `g++ --version`
(див. [Guide.md](Guide.md#перевірка-що-все-працює)).

---

## 1. VS Code

### Встановлення

| ОС | Як |
|----|----|
| Windows | <https://code.visualstudio.com> або `winget install Microsoft.VisualStudioCode`. В інсталяторі позначте **"Add to PATH"** і **"Open with Code"**. |
| macOS | <https://code.visualstudio.com> або `brew install --cask visual-studio-code`. Потім натисніть `Cmd+Shift+P` → **Shell Command: Install 'code' command in PATH**. |
| Linux | пакет `.deb` / `.rpm` з <https://code.visualstudio.com> або `sudo snap install code --classic` |

### Налаштування

1. Відкрийте папку курсу: **File → Open Folder…** (або введіть `code .`
   у терміналі всередині папки).
2. Оберіть інтерпретатор Python: `Ctrl+Shift+P` (macOS `Cmd+Shift+P`)
   → **Python: Select Interpreter** → оберіть Python 3.
3. Відкрийте вбудований термінал: **View → Terminal** (`` Ctrl+` ``).
4. Корисні налаштування (**File → Preferences → Settings**, у macOS
   **Code → Settings**): *Auto Save* → `afterDelay`, *Format On Save* → увімкнено.

### Рекомендовані розширення

| Розширення | ID | Для чого |
|------------|----|----------|
| Python | `ms-python.python` | запуск, налагодження, перевірка коду Python (разом встановлює Pylance і налагоджувач) |
| C/C++ | `ms-vscode.cpptools` | підказки й налагодження C++ |
| Code Runner | `formulahendry.code-runner` | запуск поточного файлу одним кліком |
| ESLint | `dbaeumer.vscode-eslint` | пошук помилок у JavaScript |
| Prettier | `esbenp.prettier-vscode` | форматування JavaScript / JSON / Markdown |
| Markdown All in One | `yzhang.markdown-all-in-one` | читання й редагування `.md`-файлів курсу |
| GitLens | `eamodio.gitlens` | хто і коли змінив кожен рядок |

---

## 2. Cursor

Cursor побудований на VS Code, тому меню, гарячі клавіші й налаштування
вище працюють так само.

### Встановлення

| ОС | Як |
|----|----|
| Windows | <https://cursor.com/downloads> або `winget install Anysphere.Cursor` |
| macOS | <https://cursor.com/downloads> або `brew install --cask cursor` |
| Linux | `.AppImage` / `.deb` / `.rpm` з <https://cursor.com/downloads> |

### Налаштування

1. Під час першого запуску Cursor пропонує **імпортувати налаштування й
   розширення VS Code**. Погодьтеся, якщо вже користуєтеся VS Code.
2. Встановіть команду `cursor` для терміналу: `Cmd/Ctrl+Shift+P` →
   **Shell Command: Install 'cursor' command in PATH**.
3. Відкрийте папку курсу й оберіть інтерпретатор Python, як у VS Code
   (крок 1.2 вище).

### Розширення

Cursor використовує магазин розширень **Open VSX**, а не магазин
Microsoft. Більшість розширень із таблиці вище там є. Деяких розширень
Microsoft (наприклад, Pylance і C/C++) немає; Cursor встановлює власні
замінники, або для C++ можна використати **clangd**
(`llvm-vs-code-extensions.vscode-clangd`).

---

## 3. IDE від JetBrains (PyCharm, WebStorm, CLion)

JetBrains робить окрему IDE для кожної мови:

| IDE | Мова | Ліцензія для курсу |
|-----|------|--------------------|
| **PyCharm** | Python | основні функції безкоштовні; повна версія безкоштовна для студентів |
| **WebStorm** | JavaScript | безкоштовно для некомерційного використання |
| **CLion** | C++ | безкоштовно для некомерційного використання |

Студенти можуть безкоштовно отримати всі IDE від JetBrains за
[освітньою ліцензією](https://www.jetbrains.com/community/education/#students)
(використовуйте університетську пошту).

### Встановлення

Найпростіше — через **JetBrains Toolbox App**
(<https://www.jetbrains.com/toolbox-app/>). Він встановлює й оновлює
всі IDE. Також можна встановити одну IDE напряму:

| ОС | Приклад |
|----|---------|
| Windows | `winget install JetBrains.PyCharm.Community` / `JetBrains.WebStorm` / `JetBrains.CLion` або інсталятор з jetbrains.com |
| macOS | `brew install --cask pycharm` / `webstorm` / `clion` |
| Linux | Toolbox App або `sudo snap install pycharm-community --classic` (також `webstorm`, `clion`) |

### Налаштування

1. **Відкрийте** папку курсу (*File → Open…*).
2. Оберіть інструмент мови:
   - **PyCharm:** *Settings → Project → Python Interpreter → Add
     Interpreter* → *System Interpreter* (або нове віртуальне середовище).
   - **WebStorm:** *Settings → Languages & Frameworks → Node.js* →
     оберіть інтерпретатор Node.
   - **CLion:** *Settings → Build, Execution, Deployment → Toolchains*.
     У Windows додайте **MinGW** і вкажіть шлях `C:\msys64\ucrt64`.
3. Запуск файлу: клацніть правою кнопкою → **Run** або натисніть
   `Shift+F10` (macOS `Ctrl+R`).
4. Вбудований термінал: **View → Tool Windows → Terminal**
   (`Alt+F12`, macOS `Option+F12`).

> *Settings* — це **File → Settings** у Windows / Linux
> (`Ctrl+Alt+S`) і **PyCharm/WebStorm/CLion → Settings** у macOS
> (`Cmd+,`).

---

## 4. Як додати розширення (плагіни)

### VS Code і Cursor

**У редакторі:**

1. Відкрийте панель **Extensions**: клацніть значок із чотирма
   квадратиками ліворуч або натисніть `Ctrl+Shift+X` (macOS `Cmd+Shift+X`).
2. Введіть назву або ID (наприклад, `ms-python.python`).
3. Перевірте видавця (синя галочка означає перевіреного видавця), потім
   натисніть **Install**.

**У терміналі:**

```bash
code --install-extension ms-python.python      # VS Code
cursor --install-extension ms-python.python    # Cursor
code --list-extensions                         # що встановлено
```

Щоб видалити або вимкнути розширення, натисніть значок шестірні поруч
із ним → **Uninstall** або **Disable**.

### IDE від JetBrains

1. Відкрийте **Settings → Plugins** (`Ctrl+Alt+S`, macOS `Cmd+,`).
2. Перейдіть на вкладку **Marketplace** і знайдіть плагін.
3. Натисніть **Install**, потім **Restart IDE**, якщо попросить.

На вкладці **Installed** — список ваших плагінів; там кожен можна
вимкнути. Корисні плагіни: *Rainbow Brackets*, *Key Promoter X* (вчить
гарячих клавіш), *.ignore*.
