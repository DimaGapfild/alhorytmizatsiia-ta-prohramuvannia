# Основи роботи з терміналом

**Українська** · [English](Terminal.en.md)

[← Назад до посібника](Guide.md)

Термінал (командний рядок) дає змогу керувати комп'ютером, вводячи
команди. У цьому курсі він потрібен, щоб запускати програми й працювати
з Git.

| ОС | Який термінал відкрити |
|----|------------------------|
| Windows | **PowerShell** або **Git Bash** (встановлюється разом із Git). Також **Windows Terminal**. |
| macOS | **Terminal** (`Cmd+Space` → введіть *Terminal*) |
| Linux | **Terminal** (`Ctrl+Alt+T` у більшості систем) |

Кожен редактор з [IDESetup.md](IDESetup.md) має вбудований термінал.
Користуйтеся ним: він відкривається одразу в папці проєкту.

---

## Навігація та файли

Середня колонка працює в macOS, Linux, Git Bash і PowerShell. Остання
колонка показує класичну команду Windows `cmd`, якщо вона інша.

| Дія | macOS / Linux / Git Bash / PowerShell | Windows `cmd` |
|-----|---------------------------------------|---------------|
| Показати поточну папку | `pwd` | `cd` |
| Список файлів | `ls` (усі, з деталями: `ls -la`) | `dir` |
| Перейти в папку | `cd назва-папки` | так само |
| Піднятися на рівень вище | `cd ..` | так само |
| Перейти в домашню папку | `cd ~` | `cd %USERPROFILE%` |
| Створити папку | `mkdir нова-папка` | так само |
| Створити порожній файл | `touch file.py` (PowerShell: `ni file.py`) | `type nul > file.py` |
| Показати вміст файлу | `cat file.py` | `type file.py` |
| Копіювати | `cp a.py b.py` (папку: `cp -r src dst`) | `copy a.py b.py` |
| Перемістити або перейменувати | `mv old.py new.py` | `move old.py new.py` |
| Видалити файл | `rm file.py` | `del file.py` |
| Видалити папку | `rm -r folder` | `rmdir /s folder` |
| Очистити екран | `clear` (або `Ctrl+L`) | `cls` |
| Відкрити папку в редакторі | `code .` / `cursor .` | так само |

> `rm` видаляє **без** кошика. Перевірте назву, перш ніж натиснути Enter.

Назви з пробілами беріть у лапки: `cd "Алгоритмізація та програмування"`.

---

## Запуск програм

| Мова | Команда |
|------|---------|
| Python | `python3 main.py` (Windows: `python main.py` або `py main.py`) |
| Python, інтерактивний режим | `python3` — вихід: `exit()` |
| JavaScript | `node main.js` |
| C++ (компіляція, потім запуск) | `g++ -std=c++20 -Wall main.cpp -o main`, потім `./main` (Windows: `.\main.exe`) |

Подати вхідні дані з файлу й записати результат у файл:

```bash
python3 main.py < input.txt > output.txt
node main.js < input.txt > output.txt
```

### Node.js і npm

| Дія | Команда |
|-----|---------|
| Запустити файл | `node main.js` |
| Інтерактивний режим (REPL) | `node` — вихід: `.exit` або `Ctrl+D` (Windows: двічі `Ctrl+C`) |
| Виконати один рядок коду | `node -e "console.log(2 + 3)"` |
| Перезапускати файл після кожного збереження | `node --watch main.js` |
| Передати аргументи програмі | `node main.js 5 10` (читати з `process.argv.slice(2)`) |
| Створити проєкт (з'явиться `package.json`) | `npm init -y` |
| Встановити всі пакети з `package.json` | `npm install` |
| Додати пакет | `npm install <назва>` (лише для розробки: `npm install -D <назва>`) |
| Видалити пакет | `npm uninstall <назва>` |
| Запустити скрипт із `package.json` | `npm run <скрипт>` (наприклад, `npm run test` або коротко `npm test`) |
| Запустити інструмент без встановлення | `npx <інструмент>` (наприклад, `npx eslint main.js`) |
| Показати версії | `node --version`, `npm --version` |

> `npm install` створює папку `node_modules`. Не комітьте її: додайте
> `node_modules/` до `.gitignore`.

---

## Git

| Дія | Команда |
|-----|---------|
| Завантажити репозиторій | `git clone <URL>` |
| Що змінилося | `git status` |
| Показати точні зміни | `git diff` |
| Додати файли до коміту | `git add file.py` (усі: `git add .`) |
| Зберегти коміт | `git commit -m "Коротке повідомлення"` |
| Надіслати коміти на GitHub | `git push` |
| Отримати останні зміни | `git pull` |
| Створити гілку й перейти на неї | `git switch -c назва-гілки` |
| Перейти на наявну гілку | `git switch main` |
| Список гілок | `git branch` |
| Коротка історія | `git log --oneline` |
| Скасувати зміни у файлі (ще не закомічені) | `git restore file.py` |

Встановлення та вхід — у [GitSetup.md](GitSetup.md).

---

## Корисні клавіші

| Клавіша | Що робить |
|---------|-----------|
| `Tab` | доповнює назву файлу чи папки |
| `↑` / `↓` | попередня / наступна команда |
| `Ctrl+C` | зупиняє запущену програму |
| `Ctrl+L` | очищає екран |
| `q` | вихід із `git log`, `git diff` та інших довгих виводів |
| `Ctrl+R` | пошук попередніх команд (macOS / Linux / Git Bash) |

Довідка про команду: `git help commit`, `man ls` (macOS / Linux),
`Get-Help ls` (PowerShell), `команда --help`.
