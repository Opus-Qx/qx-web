# HF release / backup: QxGram web + server (source)

## Важно (читать первым)

Hugging Face Datasets — это хостинг файлов (архивы, бинарники, манифесты), **не git-репозиторий для разработки и не платформа для деплоя этого сервера**.

Если задача — запустить QxGram Web Server, правильный путь: деплой из этого репозитория на Railway (Dockerfile `server/Dockerfile`, build context = корень репозитория), см. `server/README.md` и `HANDOFF.md`. Hugging Face здесь не заменяет Railway.

Что имеет смысл класть на Hugging Face в этом случае: **резервная копия исходников** (чистый zip без секретов) или готовые бинарные артефакты. Поэтому в папке собран именно backup-архив исходников `server/` + `web/` (+ `HANDOFF.md`), без `.env`, без `secrets/`, без `node_modules`.

## Что собрано

- `qxgram-web-source-backup/qxgram-web-source-backup-2026-12-04.zip` — чистый backup-архив исходников server/web.
- `qxgram-web-source-backup/READY.txt` — имя файла, размер в байтах, SHA-256.
- Секреты не включены: `.env`, `web-owner-password.txt`, `node_modules`, `.git` исключены.

## Ручная загрузка на Hugging Face (выполняете вы сами)

Ничего ниже не запускалось автоматически. Токен вводите только в своей консоли, не в чат и не в файлы.

### 1) Установка CLI

Актуальный пакет: `huggingface_hub` (имя пакета не менялось; CLI внутри него). Новый CLI обычно называется `hf`; в старых установках может встречаться `huggingface-cli`.

```powershell
pip install -U "huggingface_hub[cli]"
```

Проверка, какая команда есть у вас:

```powershell
hf version
# если hf не найден, попробуйте старый вариант:
huggingface-cli version
```

Если не уверены, какой вариант актуален в вашей установленной версии — используйте ту команду, которая реально отвечает `version` в вашей системе. Ниже даны оба варианта; основной — `hf`.

### 2) Вход (токен только в консоли)

```powershell
hf auth login
# старый вариант:
huggingface-cli login
```

Токен можно создать в настройках Hugging Face (Access Tokens). Не передавайте токен в чат/файлы/коммиты.

### 3) Создать датасет (если ещё не существует)

Замените `ИМЯ_АККАУНТА` и `ИМЯ_ДАТАСЕТА` на свои.

```powershell
hf repo create ИМЯ_АККАУНТА/ИМЯ_ДАТАСЕТА --repo-type dataset
# старый вариант:
huggingface-cli repo create ИМЯ_АККАУНТА/ИМЯ_ДАТАСЕТА --type dataset
```

Если датасет уже есть, команда может вернуть ошибку "already exists" — это нормально, переходите к загрузке.

### 4) Загрузить файл

Запускайте из `D:\QxGram\hf-release-web\qxgram-web-source-backup` или укажите полный путь.

```powershell
hf upload ИМЯ_АККАУНТА/ИМЯ_ДАТАСЕТА ".\qxgram-web-source-backup-2026-12-04.zip" "qxgram-web-source-backup-2026-12-04.zip" --repo-type dataset
```

Старый вариант (если у вас только `huggingface-cli` и он поддерживает `upload` в вашей версии):

```powershell
huggingface-cli upload ИМЯ_АККАУНТА/ИМЯ_ДАТАСЕТА ".\qxgram-web-source-backup-2026-12-04.zip" "qxgram-web-source-backup-2026-12-04.zip" --repo-type dataset
```

При необходимости можно также загрузить `READY.txt`:

```powershell
hf upload ИМЯ_АККАУНТА/ИМЯ_ДАТАСЕТА ".\READY.txt" "READY.txt" --repo-type dataset
```

### 5) Проверка после загрузки (скачать обратно и сравнить SHA-256)

Скачайте файл обратно в пустую папку и сравните хэш с `READY.txt`.

```powershell
mkdir D:\QxGram\hf-release-web\_verify -Force | Out-Null
hf download ИМЯ_АККАУНТА/ИМЯ_ДАТАСЕТА "qxgram-web-source-backup-2026-12-04.zip" --repo-type dataset --local-dir "D:\QxGram\hf-release-web\_verify"
Get-FileHash "D:\QxGram\hf-release-web\_verify\qxgram-web-source-backup-2026-12-04.zip" -Algorithm SHA256
```

Ожидаемый SHA-256 (из `READY.txt`):

```text
87ac98c10bd90250913ed85294e417d91366fafd225c4b8c87aa23f66e960bb1
```

Размер должен быть `36325` байт. Если SHA-256 совпал — файл загружен корректно.

Старый вариант download (если нужен):

```powershell
huggingface-cli download ИМЯ_АККАУНТА/ИМЯ_ДАТАСЕТА "qxgram-web-source-backup-2026-12-04.zip" --repo-type dataset --local-dir "D:\QxGram\hf-release-web\_verify"
```

## Примечание по деплою

Для реального запуска сервера используйте Railway + Postgres, а не Hugging Face. Текущий рабочий storage: `STORAGE_DRIVER=postgres`, `POSTGRES_MEDIA_MAX_MB=20`. Финальный Railway env-чеклист — в `server/README.md` и `HANDOFF.md`.
