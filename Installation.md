
---

## 📥 **Страница 2: Installation.md**

```markdown
# 🚀 Полная инструкция по установке

## Системные требования

- **ОС**: Ubuntu 20.04/22.04/24.04, Debian 11/12
- **Python**: 3.8 или выше
- **RAM**: минимум 256 MB
- **Диск**: минимум 1 GB свободного места

## Пошаговая установка

## Шаг 1: Подготовка сервера

```bash
# Обновление системы
sudo apt update && sudo apt upgrade -y

# Установка необходимых пакетов
sudo apt install -y python3 python3-pip python3-venv git

Шаг 2: Клонирование репозитория
# Клонировать бота
git clone https://github.com/GigaBlyate/server-bot.git
cd server-bot

Шаг 3: Создание виртуального окружения
# Создать виртуальное окружение
python3 -m venv venv

# Активировать его
source venv/bin/activate

Шаг 4: Установка зависимостей
# Обновить pip
pip install --upgrade pip

# Установить все зависимости
pip install -r requirements.txt

# Установить поддержку планировщика задач
pip install "python-telegram-bot[job-queue]"

Шаг 5: Настройка конфигурации
# Создать файл конфигурации из примера
cp config.example.py config.py

# Отредактировать конфиг
nano config.py

Заполните следующие поля:
# Токен вашего бота (получить у @BotFather)
TOKEN = "1234567890:ABCdefGHIjklMNOpqrsTUVwxyz"

# Ваш Telegram ID (узнать у @userinfobot)
ADMIN_CHAT_ID = "123456789"

# Название вашего сервера
SERVER_NAME = "My Ubuntu Server"

Шаг 6: Установка системных зависимостей
# Для работы ping
sudo apt install -y iputils-ping

# Дополнительные сетевые утилиты (опционально)
sudo apt install -y net-tools traceroute

Шаг 7: Тестовый запуск
# Запустить бота для проверки
python bot.py

Если всё работает, вы увидите:
✅ Планировщики задач запущены
✅ Бот My Server запущен
📁 JSON лог процессов: /home/user/server-bot/high_cpu_processes.json
📋 Версия бота: 1.0.2
Нажмите Ctrl+C для остановки.

Шаг 8: Настройка systemd (для постоянной работы)
# Создать сервисный файл
sudo nano /etc/systemd/system/server-bot.service

Вставьте содержимое (замените username на вашего пользователя):
[Unit]
Description=Server Management Bot
After=network.target

[Service]
Type=simple
User=username
WorkingDirectory=/home/username/server-bot
Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/home/username/server-bot/venv/bin"
ExecStart=/home/username/server-bot/venv/bin/python /home/username/server-bot/bot.py
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target

Запустить сервис:
# Перезагрузить systemd
sudo systemctl daemon-reload

# Включить автозапуск
sudo systemctl enable server-bot

# Запустить бота
sudo systemctl start server-bot

# Проверить статус
sudo systemctl status server-bot

Шаг 9: Проверка работы
# Посмотреть логи
sudo journalctl -u server-bot -f

# Проверить процесс
ps aux | grep bot.py

✅ Установка завершена!
Теперь откройте Telegram и отправьте боту команду /start. Должно появиться главное меню.

🐳 Установка через Docker (альтернативный способ)
_скоро будет добавлено_

