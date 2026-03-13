# Добро пожаловать в Wiki Server Management Bot

![Bot Logo](https://via.placeholder.com/150x150?text=Bot+Logo)

**Server Management Bot** — это мощный Telegram бот для управления сервером.
## 🌟 Возможности

| Категория | Функции |
|-----------|---------|
| **Мониторинг сервера** | CPU, RAM, диски, сеть, uptime, нагрузка |
| **Управление VPS** | Отслеживание сроков аренды сервера, напоминания, продление |
| **Диагностика** | Ping, проверка обновлений, перезагрузка |
| **Безопасность** | Генератор паролей, мониторинг процессов |
| **Обновления** | Автопроверка новых версий бота на GitHub, системы Linux |

## 📋 Содержание Wiki

| Раздел | Описание |
|--------|----------|
| **[Установка](Installation)** | Полная инструкция по установке с нуля |
| **[Настройка](Configuration)** | Конфигурация бота и параметры |
| **[Команды](Commands)** | Все доступные команды и их использование |
| **[VPS менеджер](VPS-Management)** | Управление арендой VPS серверов |
| **[Мониторинг процессов](Process-Monitoring)** | Отслеживание высокой нагрузки CPU |
| **[Обновление](Updating)** | Как обновлять бота до новых версий |
| **[FAQ](FAQ)** | Часто задаваемые вопросы |

## 🔗 Полезные ссылки

- [Репозиторий на GitHub](https://github.com/GigaBlyate/server-bot)
- [Скачать последний релиз](https://github.com/GigaBlyate/server-bot/releases)
- [Сообщить об ошибке](https://github.com/GigaBlyate/server-bot/issues)

## ⚡ Быстрый старт

```bash
# Клонировать и установить
git clone https://github.com/GigaBlyate/server-bot.git
cd server-bot
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp config.example.py config.py
# Отредактируйте config.py с вашими данными
python bot.py