Бот автоматически ежедневно проверяет есть ли обновления.
Если оно есть, придет уведомление:
```text
🔔 Доступно обновление!
Текущая версия: 1.0.1
Новая версия: 1.0.2
Скачать: https://github.com/GigaBlyate/server-bot/releases
```
### Либо можно проверять обновление вручную:

***

Откройте бота в Telegram

Нажмите Информация → О боте

Нажмите Проверить обновления

Если есть новая версия — перейдите по ссылке на релиз

***

### Обновление через git (рекомендуется)

Переходим в папку бота
```bash
cd ~/server-bot
```

Сохранить конфиг (на всякий случай)
```bash
cp config.py config.py.backup
```

Сбрасываем все локальные изменения и удаляем лишние файлы
```bash
git reset --hard HEAD
git clean -fd
```

Скачать новые файлы
```bash
git pull origin main
```

Восстанавливаем config.py
```bash
cp config.py.backup config.py
```

Активируем виртуальное окружение
```bash
source venv/bin/activate
```

Обновить зависимости
```bash
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt --upgrade
pip install "python-telegram-bot[job-queue]" --upgrade
```

Перезапустить бота
```bash
sudo systemctl restart server-bot
```

Проверить
```bash
sudo systemctl status server-bot
sudo journalctl -u server-bot -n 20 | grep "Версия"
grep -n "relativedelta" bot.py
```

### Ручное обновление (без git)
```bash
# 1. Перейти в папку бота
cd ~/server-bot

# 2. Сохранить конфиг
cp config.py config.py.backup
cp vps_data.db vps_data.db.backup

# 3. Скачать новый архив
wget https://github.com/GigaBlyate/server-bot/archive/refs/heads/main.tar.gz

# 4. Распаковать
tar -xzf main.tar.gz --strip-components=1
rm main.tar.gz

# 5. Восстановить конфиг
cp config.py.backup config.py

# 6. Обновить зависимости
source venv/bin/activate
pip install -r requirements.txt --upgrade

# 7. Перезапустить
sudo systemctl restart server-bot
```

## ❓ Частые вопросы
* Q: Нужно ли обновлять конфиг?
* A: Нет, config.py не меняется при обновлении

***

* Q: Что делать, если вышла новая версия, а бот не уведомляет?
* A: Проверьте в разделе "О боте" вручную

***

* Q: Потеряются ли данные VPS при обновлении?
* A: Нет, база данных vps_data.db сохраняется

***

* Q: Как часто выходят обновления?
* A: По мере добавления новых функций и исправления ошибок