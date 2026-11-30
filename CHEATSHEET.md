# 🧰 Git: ежедневный рабочий цикл

Шпаргалка для работы с репозиторием: от обновления `master` до пуша своей ветки.

- **Главная ветка:** `master`
- **Формат ветки:** `<тип>/<первая буква имени>-<номер-задачи>` (например `bugfix/n-work-67`)
- **Формат коммита:** `<первая буква имени><номер>: <императив на английском>` (например `NWork-67: fix upper menu`)

---

## 1. Обновить master

```bash
git switch master
git pull origin master
```

---

## 2. Создать ветку от master

```bash
git switch -c bugfix/n-work-67
```

Варианты типа ветки:

```bash
git switch -c feature/n-work-67
git switch -c refactor/n-work-67
```

Проверить, где вы находитесь:

```bash
git branch --show-current
```

---

## 3. Добавить изменения

### Полностью

```bash
git add .                      # все изменения
git add src/App.tsx            # конкретный файл
git add src/                   # папка
```

### Частями (интерактивно, по блокам)

```bash
git add -p                     # по всем файлам
git add -p src/App.tsx         # по конкретному файлу
```

| Клавиша | Действие |
|---------|----------|
| `y` | добавить **этот** блок в коммит |
| `n` | пропустить блок (останется в рабочей папке) |
| `s` | разбить блок на более мелкие (если есть неизменённые строки) |
| `e` | вручную отредактировать блок перед добавлением |
| `q` | выйти, остальное не добавлять |
| `?` | справка |

### Проверка, что попало в коммит

```bash
git status
git diff --staged
```

---

## 4. Сделать коммит

```bash
git commit -m "NWork-67: fix upper menu"
```

Императив на английском: `fix`, `add`, `remove`, `update`, `rename`, `move`, `refactor`, `improve`.

Если забыли что-то добавить в последний коммит:

```bash
git add <файл>
git commit --amend --no-edit
```

> ⚠️ `--amend` — только для **неотправленных** коммитов.

---

## 5. Перед пушем подтянуть изменения из master

Делается всегда, лишним не будет:

```bash
git fetch origin
git merge origin/master
```

---

## 6. Если появились конфликты

```bash
git status                     # просмотр где конфликты, потом открыть их в интерактивном режиме
git add <файл>                 # отметить конфликт как решённый
```

Завершить операцию:

```bash
git commit                     # если был merge
git rebase --continue          # если был rebase
```

Если передумать и отменить:

```bash
git merge --abort
git rebase --abort
```

Если конфликтов много:

```bash
git mergetool
```

---

## 7. Отправить ветку

```bash
git push -u origin bugfix/n-work-67   # первый раз для этой ветки
git push                              # дальше достаточно этого
```

---

## ⚡ Если коротко

```bash
git switch master && git pull
git switch -c feature/n-work-228
# ... работа ...
git add -p
git commit -m "NWork-228: add login form"
git fetch origin && git merge origin/master
git push -u origin feature/n-work-228
```