# 🚀 Установка бота

## Быстрая установка за 5 минут

### 1. Клонировать репозиторий
```bash
git clone https://github.com/GigaBlyate/server-bot.git
cd server-bot
```

## 2. Настроить виртуальное окружение и установить зависимости
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install "python-telegram-bot[job-queue]"
```

## 3. Создать конфиг
```bash
cp config.example.py config.py
nano config.py
# Вставьте TOKEN и ADMIN_CHAT_ID
```
### 🤖 Как получить TOKEN
Откройте Telegram

Найдите [@BotFather](https://t.me/botfather)

Отправьте команду /newbot

Введите имя бота (например, My Server Bot)

Введите username (должен заканчиваться на bot, например my_server_bot)

Скопируйте полученный токен

Пример токена: 7234567890:AAHdqTcvCH1vGWJxfSeofSAs0K5PALDsaw

## 👤 Как узнать свой Telegram ID
Напишите [@userinfobot](https://t.me/userinfobot) — он сразу покажет ваш ID

## 🔒 Безопасность
После настройки защитите файл конфигурации:
```bash
# Только владелец может читать
chmod 600 ~/server-bot/config.py
```

## 4. Установить ping (для Ubuntu/Debian)
```bash
sudo apt update
sudo apt install iputils-ping -y
```

## 5. Запустить бота
```bash
python bot.py
```

# 🔧 Запуск через systemd (для работы бота 24/7 и автозапуска после перезагрузки сервера)
## Создать сервис
```bash
sudo nano /etc/systemd/system/server-bot.service
```

## Вставить (замените username)
```ini
[Unit]
Description=Server Bot
After=network.target

#Заменить ВСЕ USERNAME!!!!
[Service]
User=username
WorkingDirectory=/home/username/server-bot
ExecStart=/home/username/server-bot/venv/bin/python /home/username/server-bot/bot.py
Restart=always

[Install]
WantedBy=multi-user.target
```

## Запустить
```bash
sudo systemctl daemon-reload
sudo systemctl enable server-bot
sudo systemctl start server-bot
```

## Полезные команды
```bash
sudo systemctl status server-bot     # проверить статус
sudo journalctl -u server-bot -f     # смотреть логи
sudo systemctl restart server-bot    # перезапустить
```

# ⚠️ Возможные проблемы
## Ошибка "ping not found"
```bash
sudo apt install iputils-ping -y
```

## Ошибка "Conflict" (два бота)
```bash
pkill -f bot.py
sudo systemctl restart server-bot
```

## Бот не видит ping в systemd
Добавьте в /etc/systemd/system/server-bot.service:
```ini
Environment="PATH=/usr/bin:/bin:/usr/sbin:/sbin:/home/USERNAME/server-bot/venv/bin"
#Заменить USERNAME на имя своей учетки
```

# ✅ Всё готово!
Отправьте боту /start в Telegram. Если появилось меню — установка прошла успешно.