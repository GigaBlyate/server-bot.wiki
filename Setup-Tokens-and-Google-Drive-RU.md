<p align="center">
  <a href="Home"><img alt="Wiki Home" src="https://img.shields.io/badge/Wiki-Home-111827?style=flat-square"></a>
  <a href="Home-RU"><img alt="Back to RU Home" src="https://img.shields.io/badge/RUS-Home-2563EB?style=flat-square"></a>
  <a href="Setup-Tokens-and-Google-Drive-EN"><img alt="English" src="https://img.shields.io/badge/ENG-Switch-16A34A?style=flat-square"></a>
</p>

<h1 align="center">🔐 Токены Telegram и Google Drive (RU)</h1>

<p align="center">
  Подробная инструкция по получению и настройке <code>BOT_TOKEN</code>, <code>ADMIN_ID</code>,
  <code>oauth-credentials.json</code>, <code>token.pickle</code> и <code>google_drive_folder_id</code>.
</p>

---

<a id="quick-nav"></a>
## Быстрая навигация

- [Что понадобится](#what-you-need)
- [Получение BOT_TOKEN](#telegram-bot-token)
- [Получение ADMIN_ID](#telegram-admin-id)
- [Как это вводится в установщике](#installer-input)
- [Google Drive: общий план](#google-drive)
- [Шаг 1. Google Cloud проект и Drive API](#google-cloud-project)
- [Шаг 2. OAuth Desktop App](#oauth-desktop-app)
- [Шаг 3. Файл oauth-credentials.json](#oauth-json)
- [Шаг 4. Получение token.pickle — рекомендуемый способ](#token-pickle-recommended)
- [Шаг 5. Передача файлов на сервер](#copy-files-to-server)
- [Шаг 6. Получение ID папки Google Drive](#google-drive-folder-id)
- [Шаг 7. Сохранение google_drive_folder_id в боте](#save-folder-id)
- [Проверка, что всё работает](#verification)
- [Частые ошибки](#common-errors)

---

<a id="what-you-need"></a>
## Что понадобится

Для минимального запуска бота нужны всего два значения:

- `BOT_TOKEN`
- `ADMIN_ID`

Для Google Drive-бэкапов дополнительно нужны:

- `oauth-credentials.json`
- `token.pickle`
- `google_drive_folder_id`

---

<a id="telegram-bot-token"></a>
## 1) Получение `BOT_TOKEN`

### Что это такое
`BOT_TOKEN` — это секретный токен Telegram-бота, который выдаёт **@BotFather**.

### Кому писать
В Telegram нужно написать **[@BotFather](https://t.me/BotFather)**.

### Что писать
Порядок такой:

1. Открыть чат с **@BotFather**
2. Отправить команду:

```text
/newbot
```

3. BotFather попросит:
   - **название** бота
   - **username** бота, который должен заканчиваться на `bot`

Пример:

```text
My Server Bot
my_server_guard_bot
```

4. После этого BotFather пришлёт токен вида:

```text
1234567890:AAExampleRealTokenStringHere
```

### Что делать с этим токеном
Сохраните его.  
Именно его установщик спросит как:

```text
Введите BOT_TOKEN от BotFather:
```

### Важно
- Никому не отправляйте этот токен
- Не публикуйте токен в GitHub
- Если токен утёк — перевыпустите его через BotFather

---

<a id="telegram-admin-id"></a>
## 2) Получение `ADMIN_ID`

### Что это такое
`ADMIN_ID` — это Telegram ID владельца, которому разрешено управлять ботом.

Бот в этой версии работает по строгому правилу:

- только один владелец
- только private chat
- `effective_user.id` должен совпадать с `ADMIN_ID`

### Надёжный способ без сторонних ботов
Этот способ использует **официальный Telegram Bot API**.

#### Шаг 1. Создайте бота и получите `BOT_TOKEN`
Сначала нужен уже готовый токен из шага выше.

#### Шаг 2. Откройте своего бота в Telegram
Перейдите по адресу:

```text
https://t.me/<USERNAME_ВАШЕГО_БОТА>
```

или просто найдите бота в Telegram.

#### Шаг 3. Напишите боту любое сообщение
Например:

```text
/start
```

или просто:

```text
hello
```

#### Шаг 4. Запросите обновления через Telegram API
На своём компьютере или сервере выполните:

```bash
curl "https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates"
```

Пример:

```bash
curl "https://api.telegram.org/bot1234567890:AAExampleRealTokenStringHere/getUpdates"
```

#### Шаг 5. Найдите свой ID
В ответе ищите такие поля:

```json
"from": {
  "id": 123456789,
```

и/или

```json
"chat": {
  "id": 123456789,
```

Если вы пишете боту **в личку**, то это и есть ваш `ADMIN_ID`.

### Что вводить в установщик
Установщик спросит:

```text
Введите ADMIN_ID администратора Telegram:
```

Туда вставляется найденное число, например:

```text
123456789
```

### Важно
Если указать неверный `ADMIN_ID`, бот будет запускаться, но не пустит вас в управление.

---

<a id="installer-input"></a>
## 3) Как это вводится в установщике

Во время установки скрипт последовательно спрашивает:

```text
Введите BOT_TOKEN от BotFather:
Введите ADMIN_ID администратора Telegram:
```

Пример заполнения:

```text
BOT_TOKEN=1234567890:AAExampleRealTokenStringHere
ADMIN_ID=123456789
```

Эти значения записываются в `.env` проекта.

---

<a id="google-drive"></a>
## 4) Google Drive для бэкапов — общий план

Чтобы бот мог выгружать архивы в ваш Google Drive, нужно:

1. создать проект в **Google Cloud**
2. включить **Google Drive API**
3. создать OAuth-клиент типа **Desktop app**
4. скачать JSON-файл и сохранить как `oauth-credentials.json`
5. получить пользовательский токен `token.pickle`
6. узнать ID папки на Google Drive
7. сохранить этот ID в настройках бота
8. перезапустить сервис и сделать тестовый бэкап

---

<a id="google-cloud-project"></a>
## 5) Шаг 1. Создайте проект в Google Cloud и включите Drive API

### Куда заходить
Откройте **Google Cloud Console**:

- [Google Cloud Console](https://console.cloud.google.com/)
- [Google Drive API Quickstart (official)](https://developers.google.com/workspace/drive/api/quickstart/python)

### Что делать
1. Войти в свой Google-аккаунт
2. Создать новый проект или выбрать существующий
3. Перейти к включению API
4. Включить **Google Drive API**

### После этого
Нужно настроить OAuth.

---

<a id="oauth-desktop-app"></a>
## 6) Шаг 2. Создайте OAuth-клиент типа Desktop App

Согласно актуальной документации Google для desktop-приложений нужен **OAuth Client ID** типа **Desktop app**.

### Что делать
1. Откройте раздел **Google Auth Platform**
2. При необходимости заполните экран согласия / branding
3. Перейдите в **Clients**
4. Нажмите **Create Client**
5. Выберите:
   - **Application type:** `Desktop app`
6. Дайте имя, например:

```text
G-PANEL BOT Drive Backup
```

7. Сохраните клиент
8. Скачайте JSON-файл

---

<a id="oauth-json"></a>
## 7) Шаг 3. Подготовьте `oauth-credentials.json`

### Что это такое
Это JSON-файл OAuth-клиента, скачанный из Google Cloud.

### Что с ним делать
Переименуйте скачанный файл в:

```text
oauth-credentials.json
```

### Где он должен лежать
В каталоге проекта бота:

```text
~/server-bot/oauth-credentials.json
```

Если проект расположен в другом месте — кладите файл в корень проекта рядом с:

- `bot.py`
- `vps_data.db`
- `token.pickle`

---

<a id="token-pickle-recommended"></a>
## 8) Шаг 4. Получение `token.pickle` — рекомендуемый способ

> **Рекомендуемый способ:** получить `token.pickle` **на локальном компьютере с браузером**, а затем скопировать файл на сервер.

### Почему именно так
В текущем проекте есть файл `auth_manual.py`, но он использует устаревший **OAuth OOB flow**.  
Google больше не поддерживает OOB-поток для новых интеграций, поэтому этот старый сценарий может не сработать.

### Что использовать вместо этого
Нужно выполнить авторизацию через современный flow для desktop app с локальным callback.

### Подготовка на локальном ПК
Создайте временное окружение и установите библиотеки:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade google-api-python-client google-auth-httplib2 google-auth-oauthlib
```

Убедитесь, что рядом лежит файл:

```text
oauth-credentials.json
```

### Скрипт для генерации `token.pickle`
Создайте файл `generate_gdrive_token.py` со следующим содержимым:

```python
from google_auth_oauthlib.flow import InstalledAppFlow
import pickle

SCOPES = ["https://www.googleapis.com/auth/drive.file"]

flow = InstalledAppFlow.from_client_secrets_file(
    "oauth-credentials.json",
    SCOPES,
)
creds = flow.run_local_server(port=0)

with open("token.pickle", "wb") as f:
    pickle.dump(creds, f)

print("Done: token.pickle created")
```

Запустите:

```bash
python3 generate_gdrive_token.py
```

На Windows 11:
```bash
py -3 .\generate_gdrive_token.py
```

### Что произойдёт
1. Откроется браузер
2. Google попросит войти в аккаунт
3. Нужно разрешить доступ
4. После успешного подтверждения рядом появится:

```text
token.pickle
```

### Что это за токен
Это пользовательский OAuth-токен, который позволит боту загружать файлы в ваш Google Drive.

---

<a id="copy-files-to-server"></a>
## 9) Шаг 5. Передайте файлы на сервер

После получения `oauth-credentials.json` и `token.pickle` нужно скопировать их в проект.

### Пример через `scp`

```bash
scp oauth-credentials.json user@your-server:~/server-bot/
scp token.pickle user@your-server:~/server-bot/
```

### Выставьте права
На сервере выполните:

```bash
chmod 600 ~/server-bot/oauth-credentials.json ~/server-bot/token.pickle
```

---

<a id="google-drive-folder-id"></a>
## 10) Шаг 6. Получите `google_drive_folder_id`

### Что это такое
Это ID папки на вашем Google Drive, куда бот будет складывать архивы.

### Как создать папку
1. Откройте [Google Drive](https://drive.google.com/)
2. Создайте отдельную папку, например:

```text
server-bot-backups
```

3. Откройте эту папку в браузере

### Где взять ID
Ссылка будет выглядеть примерно так:

```text
https://drive.google.com/drive/folders/1AbCdEfGhIjKlMnOpQrStUvWxYz123456
```

Всё, что идёт после `/folders/`, и есть ваш `google_drive_folder_id`:

```text
1AbCdEfGhIjKlMnOpQrStUvWxYz123456
```

---

<a id="save-folder-id"></a>
## 11) Шаг 7. Сохраните `google_drive_folder_id` в боте

В текущем билде бот уже умеет **показывать статус Google Drive** и **загружать архив**, если папка настроена.  
Но если в вашем меню ещё нет отдельной кнопки для ввода ID папки, самый надёжный способ — записать значение напрямую в SQLite.

### Команда для сохранения ID
На сервере выполните:

```bash
sqlite3 ~/server-bot/vps_data.db \
"INSERT INTO settings(key, value) VALUES('google_drive_folder_id', 'YOUR_FOLDER_ID')
 ON CONFLICT(key) DO UPDATE SET value=excluded.value;"
```

Замените `YOUR_FOLDER_ID` на реальный ID папки.

Пример:

```bash
sqlite3 ~/server-bot/vps_data.db \
"INSERT INTO settings(key, value) VALUES('google_drive_folder_id', '1AbCdEfGhIjKlMnOpQrStUvWxYz123456')
 ON CONFLICT(key) DO UPDATE SET value=excluded.value;"
```

### Проверка
Проверьте, что значение записалось:

```bash
sqlite3 ~/server-bot/vps_data.db \
"SELECT key, value FROM settings WHERE key='google_drive_folder_id';"
```

---

<a id="restart-service"></a>
## 12) Перезапустите сервис

После добавления OAuth-файлов и ID папки перезапустите бота:

```bash
sudo systemctl restart server-bot
```

Проверить статус можно так:

```bash
sudo systemctl status server-bot
```

---

<a id="verification"></a>
## 13) Проверка, что всё работает

### Что проверить в файлах
На сервере должны существовать:

```text
~/server-bot/oauth-credentials.json
~/server-bot/token.pickle
~/server-bot/vps_data.db
```

### Что проверить в боте
Откройте:

**Бэкап → Настройки Google Drive**

Там должны быть отмечены как найденные:

- `oauth-credentials.json`
- `token.pickle`
- `vps_data.db`

### Тестовая проверка
1. Откройте `/backup`
2. Выберите **Базовый бэкап**
3. Подтвердите создание
4. Дождитесь сообщения о создании архива
5. Проверьте, появился ли файл в нужной папке Google Drive

---

<a id="common-errors"></a>
## 14) Частые ошибки

### Ошибка: bot работает, но не отвечает именно вам
Причина почти всегда одна из двух:

- неверный `ADMIN_ID`
- вы пишете боту не в **личном чате**

### Ошибка: `oauth-credentials.json not found`
Файл лежит не там, где нужно.  
Он должен быть в корне проекта.

### Ошибка: `token.pickle` отсутствует
Google OAuth ещё не завершён, либо токен не скопирован на сервер.

### Ошибка: Google OAuth через `auth_manual.py` не даёт код / не работает
Это ожидаемо для старого OOB-потока.  
Используйте **рекомендуемый способ через локальный браузер и `InstalledAppFlow.run_local_server()`**.

### Ошибка: бэкап создаётся локально, но в Drive не улетает
Проверьте по порядку:

1. есть ли `oauth-credentials.json`
2. есть ли `token.pickle`
3. сохранён ли `google_drive_folder_id`
4. есть ли доступ у токена к нужному Google-аккаунту
5. перезапускался ли сервис после настройки

---

## Полезные официальные ссылки

- [Telegram: From BotFather to “Hello World”](https://core.telegram.org/bots/tutorial)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Google Drive API Python Quickstart](https://developers.google.com/workspace/drive/api/quickstart/python)
- [Google OAuth OOB Migration Guide](https://developers.google.com/identity/protocols/oauth2/resources/oob-migration)

---

## Краткий чек-лист

### Telegram
- [ ] написать `@BotFather`
- [ ] выполнить `/newbot`
- [ ] получить `BOT_TOKEN`
- [ ] написать сообщение своему боту
- [ ] через `getUpdates` достать `ADMIN_ID`

### Google Drive
- [ ] создать проект в Google Cloud
- [ ] включить Google Drive API
- [ ] создать OAuth Client типа **Desktop app**
- [ ] скачать и переименовать файл в `oauth-credentials.json`
- [ ] получить `token.pickle` на локальной машине
- [ ] скопировать оба файла на сервер
- [ ] узнать ID папки Google Drive
- [ ] записать `google_drive_folder_id`
- [ ] перезапустить `server-bot`
- [ ] сделать тестовый бэкап
