# Подробная инструкция по установке Fail2Ban Telegram Bot на выделенном сервере

Это руководство проведет вас через весь процесс установки и настройки бота на выделенном сервере с нуля.

## Содержание

1. [Требования к системе](#требования-к-системе)
2. [Подготовка Telegram бота](#подготовка-telegram-бота)
3. [Подготовка сервера](#подготовка-сервера)
4. [Установка Fail2Ban](#установка-fail2ban)
5. [Установка Docker и Docker Compose](#установка-docker-и-docker-compose)
6. [Установка бота](#установка-бота)
7. [Настройка и запуск](#настройка-и-запуск)
8. [Проверка работы](#проверка-работы)
9. [Настройка автозапуска](#настройка-автозапуска)
10. [Мониторинг и обслуживание](#мониторинг-и-обслуживание)
11. [Обновление бота](#обновление-бота)
12. [Решение проблем](#решение-проблем)

---

## Требования к системе

### Минимальные требования

- **OS**: Ubuntu 20.04/22.04, Debian 10/11, CentOS 7/8, или любой Linux с поддержкой Docker
- **RAM**: 512 MB (рекомендуется 1 GB)
- **CPU**: 1 ядро (рекомендуется 2)
- **Диск**: 2 GB свободного места
- **Сеть**: Доступ к интернету для связи с Telegram API

### Необходимое ПО

- Git
- Docker (версия 20.10+)
- Docker Compose (версия 1.29+ или Docker Compose V2)
- Fail2Ban (версия 0.10+)

---

## Подготовка Telegram бота

### 1. Создание бота

1. Откройте Telegram и найдите бота [@BotFather](https://t.me/BotFather)
2. Отправьте команду `/newbot`
3. Введите имя вашего бота (например: `My Fail2Ban Monitor`)
4. Введите username бота (должен заканчиваться на `bot`, например: `my_fail2ban_bot`)
5. Сохраните полученный **токен** (выглядит как `123456789:ABCDefGhIJKlmNoPQRsTUVwxyZ`)

### 2. Получение Chat ID

#### Для личного чата:

1. Найдите бота [@userinfobot](https://t.me/userinfobot) в Telegram
2. Отправьте ему команду `/start`
3. Бот вернет ваш **Chat ID** (например: `123456789`)

#### Для группового чата:

1. Создайте группу в Telegram
2. Добавьте в группу своего бота (созданного через @BotFather)
3. Добавьте в группу бота [@RawDataBot](https://t.me/RawDataBot)
4. В сообщении от @RawDataBot найдите строку `"chat":{"id":` и скопируйте значение ID
5. ID группы будет отрицательным числом (например: `-987654321`)
6. Удалите @RawDataBot из группы

**Важно**: Если используете группу, убедитесь, что ваш бот имеет права на отправку сообщений.

---

## Подготовка сервера

### 1. Подключение к серверу

```bash
ssh username@your-server-ip
```

### 2. Обновление системы

#### Ubuntu/Debian:
```bash
sudo apt update && sudo apt upgrade -y
```

#### CentOS/RHEL:
```bash
sudo yum update -y
```

### 3. Установка базовых инструментов

#### Ubuntu/Debian:
```bash
sudo apt install -y git curl wget nano htop net-tools
```

#### CentOS/RHEL:
```bash
sudo yum install -y git curl wget nano htop net-tools
```

---

## Установка Fail2Ban

### Ubuntu/Debian

```bash
# Установка Fail2Ban
sudo apt install -y fail2ban

# Запуск и включение автозапуска
sudo systemctl start fail2ban
sudo systemctl enable fail2ban

# Проверка статуса
sudo systemctl status fail2ban
```

### CentOS/RHEL

```bash
# Установка EPEL репозитория (если еще не установлен)
sudo yum install -y epel-release

# Установка Fail2Ban
sudo yum install -y fail2ban fail2ban-systemd

# Запуск и включение автозапуска
sudo systemctl start fail2ban
sudo systemctl enable fail2ban

# Проверка статуса
sudo systemctl status fail2ban
```

### Базовая настройка Fail2Ban

1. Создайте локальный конфигурационный файл:

```bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

2. Отредактируйте конфигурацию:

```bash
sudo nano /etc/fail2ban/jail.local
```

3. Найдите и измените следующие параметры (опционально):

```ini
[DEFAULT]
# Время блокировки (в секундах), -1 = навсегда
bantime = 3600

# Время, в течение которого считаются попытки
findtime = 600

# Максимальное количество попыток
maxretry = 5

[sshd]
enabled = true
port = ssh
logpath = /var/log/auth.log  # Для Ubuntu/Debian
# logpath = /var/log/secure   # Для CentOS/RHEL
```

4. Перезапустите Fail2Ban:

```bash
sudo systemctl restart fail2ban
```

5. Проверьте статус jail'ов:

```bash
sudo fail2ban-client status
```

### Настройка прав на лог-файл

Убедитесь, что лог-файл Fail2Ban доступен для чтения:

```bash
# Проверка текущих прав
ls -la /var/log/fail2ban.log

# Если файла нет, создайте его
sudo touch /var/log/fail2ban.log

# Установка прав на чтение для всех
sudo chmod 644 /var/log/fail2ban.log

# Или добавьте пользователя Docker в группу adm (для Ubuntu/Debian)
sudo usermod -aG adm $USER
```

---

## Установка Docker и Docker Compose

### Установка Docker

#### Ubuntu/Debian (автоматический скрипт):

```bash
# Удаление старых версий (если есть)
sudo apt remove -y docker docker-engine docker.io containerd runc

# Установка Docker с помощью официального скрипта
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Добавление пользователя в группу docker
sudo usermod -aG docker $USER

# Применение изменений (требуется перелогиниться)
newgrp docker

# Включение автозапуска Docker
sudo systemctl enable docker
sudo systemctl start docker
```

#### CentOS/RHEL:

```bash
# Удаление старых версий
sudo yum remove -y docker docker-common docker-selinux docker-engine

# Установка зависимостей
sudo yum install -y yum-utils device-mapper-persistent-data lvm2

# Добавление репозитория Docker
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

# Установка Docker
sudo yum install -y docker-ce docker-ce-cli containerd.io

# Запуск Docker
sudo systemctl start docker
sudo systemctl enable docker

# Добавление пользователя в группу docker
sudo usermod -aG docker $USER
newgrp docker
```

### Проверка установки Docker

```bash
# Проверка версии
docker --version

# Тестовый запуск
docker run hello-world
```

Вы должны увидеть сообщение "Hello from Docker!"

### Установка Docker Compose

#### Метод 1: Установка Docker Compose V2 (рекомендуется)

Docker Compose V2 обычно устанавливается вместе с Docker Desktop или можно установить плагин:

```bash
# Установка Docker Compose V2 как плагина
sudo apt install -y docker-compose-plugin
# или для CentOS/RHEL
sudo yum install -y docker-compose-plugin
```

Проверка:
```bash
docker compose version
```

#### Метод 2: Установка Docker Compose V1 (legacy)

```bash
# Скачивание последней версии
sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# Установка прав на выполнение
sudo chmod +x /usr/local/bin/docker-compose

# Создание символической ссылки
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

Проверка:
```bash
docker-compose --version
```

---

## Установка бота

### 1. Клонирование репозитория

```bash
# Переход в домашнюю директорию
cd ~

# Клонирование репозитория
git clone https://github.com/anrulev/fail2ban-telegram-bot.git

# Переход в директорию проекта
cd fail2ban-telegram-bot
```

### 2. Проверка файлов

```bash
# Просмотр содержимого директории
ls -la

# Должны быть следующие файлы:
# - fail2ban-telegram-bot.py
# - version.py
# - Dockerfile
# - docker-compose.yml
# - requirements.txt
# - .env.example
# - run.sh
# - check_bot.sh
```

---

## Настройка и запуск

### 1. Создание файла конфигурации

```bash
# Копирование примера конфигурации
cp .env.example .env

# Редактирование конфигурации
nano .env
```

### 2. Заполнение параметров

Вставьте следующее содержимое, заменив значения на свои:

```ini
# Токен Telegram бота (полученный от @BotFather)
TELEGRAM_BOT_TOKEN=123456789:ABCDefGhIJKlmNoPQRsTUVwxyZ

# ID чата для отправки уведомлений
TELEGRAM_CHAT_ID=123456789

# Интервал проверки лога в секундах (по умолчанию: 60)
CHECK_INTERVAL=60

# Максимальное количество уведомлений за одну проверку (по умолчанию: 10)
MAX_ALERTS_PER_RUN=10

# Имя хоста (опционально, автоматически определяется если не указано)
HOSTNAME=my-server-01

# Включить команды /status и /jails (требует fail2ban-client в контейнере)
# По умолчанию: false
ENABLE_FAIL2BAN_STATUS=false
```

**Важно**: Замените `TELEGRAM_BOT_TOKEN` и `TELEGRAM_CHAT_ID` на реальные значения!

Сохраните файл: `Ctrl+O`, затем `Enter`, затем `Ctrl+X`

### 3. Проверка путей к логам

Убедитесь, что путь к логу Fail2Ban корректен:

```bash
# Проверка существования файла
ls -la /var/log/fail2ban.log

# Если файл находится в другом месте, найдите его:
sudo find /var/log -name "fail2ban.log"

# Если файл в другом месте, обновите docker-compose.yml
```

### 4. Настройка docker-compose.yml (опционально)

Если лог-файл находится в другом месте, отредактируйте `docker-compose.yml`:

```bash
nano docker-compose.yml
```

Измените путь в секции volumes:

```yaml
volumes:
  - /var/log/fail2ban.log:/var/log/fail2ban.log:ro  # Измените этот путь
  - ./logs:/app/logs
```

### 5. Запуск бота

#### Вариант 1: Использование скрипта (рекомендуется)

```bash
# Установка прав на выполнение
chmod +x run.sh

# Запуск бота
./run.sh
```

#### Вариант 2: Ручной запуск

```bash
# Создание директории для логов
mkdir -p logs
chmod 755 logs

# Запуск контейнера
docker-compose up -d --build
```

### 6. Проверка запуска

```bash
# Просмотр статуса контейнеров
docker-compose ps

# Должен быть запущен контейнер fail2ban-telegram-bot со статусом "Up"

# Просмотр логов
docker-compose logs -f

# Для выхода из просмотра логов нажмите Ctrl+C
```

---

## Проверка работы

### 1. Тест команды /start

1. Откройте Telegram
2. Найдите своего бота (по username, который вы создали)
3. Отправьте команду `/start`
4. Бот должен ответить приветственным сообщением с версией

### 2. Просмотр логов бота

```bash
# Просмотр последних логов
docker logs fail2ban-telegram-bot --tail 50

# Постоянный просмотр логов в реальном времени
docker logs -f fail2ban-telegram-bot
```

### 3. Тест уведомлений о блокировке

Создайте тестовую блокировку:

```bash
# Проверка доступных jail'ов
sudo fail2ban-client status

# Создание тестовой блокировки (замените sshd на имя вашего jail)
sudo fail2ban-client set sshd banip 192.168.1.100

# Проверка логов бота
docker logs fail2ban-telegram-bot --tail 20

# В Telegram должно прийти уведомление о блокировке

# Разблокировка тестового IP
sudo fail2ban-client set sshd unbanip 192.168.1.100
```

### 4. Использование скрипта проверки

```bash
# Установка прав на выполнение
chmod +x check_bot.sh

# Запуск проверки
./check_bot.sh
```

Скрипт проверит:
- Статус контейнера
- Ошибки в логах
- Доступ к лог-файлу Fail2Ban
- Переменные окружения

---

## Настройка автозапуска

Контейнер уже настроен на автоматический перезапуск (параметр `restart: unless-stopped` в docker-compose.yml).

### Проверка автозапуска

```bash
# Перезагрузка сервера
sudo reboot

# После перезагрузки подключитесь снова
ssh username@your-server-ip

# Проверка, что контейнер запущен
docker ps | grep fail2ban-telegram-bot
```

### Дополнительная настройка через systemd (опционально)

Если вы хотите управлять ботом через systemd:

```bash
# Создание systemd unit файла
sudo nano /etc/systemd/system/fail2ban-telegram-bot.service
```

Вставьте следующее содержимое:

```ini
[Unit]
Description=Fail2Ban Telegram Bot
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/home/YOUR_USERNAME/fail2ban-telegram-bot
ExecStart=/usr/bin/docker-compose up -d
ExecStop=/usr/bin/docker-compose down
User=YOUR_USERNAME

[Install]
WantedBy=multi-user.target
```

**Важно**: Замените `YOUR_USERNAME` на ваше имя пользователя!

Активация сервиса:

```bash
# Перезагрузка systemd
sudo systemctl daemon-reload

# Включение автозапуска
sudo systemctl enable fail2ban-telegram-bot

# Управление сервисом
sudo systemctl start fail2ban-telegram-bot
sudo systemctl stop fail2ban-telegram-bot
sudo systemctl restart fail2ban-telegram-bot
sudo systemctl status fail2ban-telegram-bot
```

---

## Мониторинг и обслуживание

### Просмотр логов

```bash
# Логи контейнера Docker
docker logs fail2ban-telegram-bot

# Последние 100 строк
docker logs fail2ban-telegram-bot --tail 100

# В реальном времени
docker logs -f fail2ban-telegram-bot

# Логи бота (из файла)
tail -f logs/fail2ban_bot.log

# Логи Fail2Ban
sudo tail -f /var/log/fail2ban.log
```

### Мониторинг ресурсов

```bash
# Использование ресурсов контейнером
docker stats fail2ban-telegram-bot

# Детальная информация о контейнере
docker inspect fail2ban-telegram-bot
```

### Команды управления

```bash
# Остановка бота
docker-compose stop

# Запуск бота
docker-compose start

# Перезапуск бота
docker-compose restart

# Остановка и удаление контейнера
docker-compose down

# Запуск с пересборкой образа
docker-compose up -d --build

# Просмотр статуса
docker-compose ps
```

### Ротация логов

Создайте конфигурацию для logrotate:

```bash
sudo nano /etc/logrotate.d/fail2ban-telegram-bot
```

Вставьте:

```
/home/YOUR_USERNAME/fail2ban-telegram-bot/logs/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    create 644 YOUR_USERNAME YOUR_USERNAME
}
```

Тест ротации:

```bash
sudo logrotate -f /etc/logrotate.d/fail2ban-telegram-bot
```

---

## Обновление бота

### 1. Остановка текущей версии

```bash
cd ~/fail2ban-telegram-bot
docker-compose down
```

### 2. Получение обновлений

```bash
# Сохранение изменений в .env (если есть)
cp .env .env.backup

# Получение последних изменений
git pull

# Восстановление .env (если он был перезаписан)
mv .env.backup .env
```

### 3. Пересборка и запуск

```bash
# Пересборка образа и запуск
docker-compose up -d --build

# Проверка логов
docker-compose logs -f
```

### Автоматизация обновлений

Создайте скрипт для обновления:

```bash
nano ~/update-fail2ban-bot.sh
```

Вставьте:

```bash
#!/bin/bash
cd ~/fail2ban-telegram-bot
echo "Остановка бота..."
docker-compose down
echo "Получение обновлений..."
git pull
echo "Пересборка и запуск..."
docker-compose up -d --build
echo "Проверка статуса..."
sleep 3
docker-compose ps
echo "Обновление завершено!"
```

Установка прав:

```bash
chmod +x ~/update-fail2ban-bot.sh
```

Использование:

```bash
~/update-fail2ban-bot.sh
```

---

## Решение проблем

### Проблема: Бот не отправляет уведомления

**Решение 1: Проверка токена и Chat ID**

```bash
# Проверка переменных окружения в контейнере
docker exec fail2ban-telegram-bot env | grep TELEGRAM

# Должны быть:
# TELEGRAM_BOT_TOKEN=ваш_токен
# TELEGRAM_CHAT_ID=ваш_chat_id
```

Если значения пустые или неверные, проверьте файл `.env` и перезапустите бот.

**Решение 2: Проверка доступа к Telegram API**

```bash
# Тест подключения к Telegram API из контейнера
docker exec fail2ban-telegram-bot curl -s https://api.telegram.org/bot<YOUR_TOKEN>/getMe

# Замените <YOUR_TOKEN> на ваш токен
```

Должен вернуться JSON с информацией о боте.

**Решение 3: Проверка брандмауэра**

```bash
# Проверка, что порт 443 открыт для исходящих соединений
sudo iptables -L OUTPUT -n | grep 443

# Или проверка через telnet
telnet api.telegram.org 443
```

### Проблема: Контейнер не запускается

**Решение 1: Просмотр ошибок**

```bash
# Просмотр логов Docker
docker logs fail2ban-telegram-bot

# Просмотр событий Docker
docker events
```

**Решение 2: Проверка синтаксиса docker-compose.yml**

```bash
# Валидация конфигурации
docker-compose config

# Если есть ошибки, они будут показаны
```

**Решение 3: Проверка прав доступа**

```bash
# Проверка прав на директорию logs
ls -la logs/

# Создание директории с правами, если нужно
rm -rf logs
mkdir -p logs
chmod 755 logs
```

### Проблема: Ошибка доступа к лог-файлу Fail2Ban

**Симптомы**: В логах бота ошибка "Permission denied" или "File not found"

**Решение 1: Проверка существования файла**

```bash
# Проверка файла
ls -la /var/log/fail2ban.log

# Если файла нет
sudo systemctl restart fail2ban
sudo systemctl status fail2ban
```

**Решение 2: Установка прав**

```bash
# Установка прав на чтение для всех
sudo chmod 644 /var/log/fail2ban.log

# Проверка
ls -la /var/log/fail2ban.log
```

**Решение 3: Добавление в группу**

```bash
# Узнать группу файла
stat -c '%G' /var/log/fail2ban.log

# Добавить пользователя в группу (например, adm)
sudo usermod -aG adm $USER

# Перелогиниться
exit
# Подключиться снова
ssh username@your-server-ip
```

**Решение 4: Использование privileged режима (не рекомендуется)**

Отредактируйте `docker-compose.yml`:

```yaml
services:
  fail2ban-bot:
    # ... существующие настройки ...
    privileged: true
```

Перезапустите:

```bash
docker-compose down
docker-compose up -d
```

### Проблема: Команды /status и /jails не работают

**Причина**: По умолчанию эти команды отключены, так как требуют `fail2ban-client` внутри контейнера.

**Решение**: Создайте расширенный образ с установленным fail2ban-client:

1. Создайте Dockerfile.status:

```bash
nano Dockerfile.status
```

```dockerfile
FROM fail2ban-telegram-bot:latest
USER root
RUN apt-get update && \
    apt-get install -y --no-install-recommends fail2ban && \
    rm -rf /var/lib/apt/lists/*
USER botuser
```

2. Соберите образ:

```bash
docker build -t fail2ban-telegram-bot:extended -f Dockerfile.status .
```

3. Обновите docker-compose.yml:

```yaml
services:
  fail2ban-bot:
    image: fail2ban-telegram-bot:extended
    # build: .  # Закомментируйте эту строку
    # ... остальное без изменений ...
    environment:
      - ENABLE_FAIL2BAN_STATUS=true
    volumes:
      - /var/log/fail2ban.log:/var/log/fail2ban.log:ro
      - /var/run/fail2ban/fail2ban.sock:/var/run/fail2ban/fail2ban.sock:ro
      - ./logs:/app/logs
```

4. Перезапустите:

```bash
docker-compose down
docker-compose up -d
```

### Проблема: Высокое использование ресурсов

**Решение**: Увеличьте интервал проверки в `.env`:

```ini
CHECK_INTERVAL=120  # Увеличено с 60 до 120 секунд
```

Перезапустите бот:

```bash
docker-compose restart
```

### Проблема: Бот не отправляет все блокировки

**Причина**: Слишком много блокировок за один раз, срабатывает ограничение `MAX_ALERTS_PER_RUN`.

**Решение**: Увеличьте лимит в `.env`:

```ini
MAX_ALERTS_PER_RUN=50  # Увеличено с 10 до 50
```

Или уменьшите интервал проверки для более частой отправки:

```ini
CHECK_INTERVAL=30  # Уменьшено с 60 до 30 секунд
```

### Получение помощи

Если проблема не решена:

1. Соберите диагностическую информацию:

```bash
# Создайте файл с диагностикой
{
  echo "=== System Info ==="
  uname -a
  echo ""
  echo "=== Docker Version ==="
  docker --version
  docker-compose --version
  echo ""
  echo "=== Container Status ==="
  docker ps -a | grep fail2ban
  echo ""
  echo "=== Container Logs ==="
  docker logs fail2ban-telegram-bot --tail 50
  echo ""
  echo "=== Fail2Ban Status ==="
  sudo fail2ban-client status
  echo ""
  echo "=== Log File Permissions ==="
  ls -la /var/log/fail2ban.log
} > ~/fail2ban-bot-diagnostics.txt

cat ~/fail2ban-bot-diagnostics.txt
```

2. Создайте issue на GitHub: https://github.com/anrulev/fail2ban-telegram-bot/issues
3. Приложите файл диагностики (удалите чувствительные данные!)

---

## Полезные команды

### Управление Docker

```bash
# Просмотр всех контейнеров
docker ps -a

# Просмотр образов
docker images

# Удаление неиспользуемых образов и контейнеров
docker system prune -a

# Просмотр использования диска Docker
docker system df
```

### Управление Fail2Ban

```bash
# Статус всех jail'ов
sudo fail2ban-client status

# Статус конкретного jail
sudo fail2ban-client status sshd

# Разблокировка IP
sudo fail2ban-client set sshd unbanip 1.2.3.4

# Блокировка IP
sudo fail2ban-client set sshd banip 1.2.3.4

# Перезагрузка Fail2Ban
sudo systemctl restart fail2ban

# Проверка конфигурации
sudo fail2ban-client -d
```

### Резервное копирование

```bash
# Создание backup конфигурации
tar -czf fail2ban-bot-backup-$(date +%Y%m%d).tar.gz \
  ~/.fail2ban-telegram-bot/.env \
  ~/.fail2ban-telegram-bot/logs

# Восстановление
tar -xzf fail2ban-bot-backup-20250101.tar.gz -C ~/
```

---

## Рекомендации по безопасности

1. **Используйте непривилегированного пользователя** - не запускайте бота от root
2. **Ограничьте доступ к .env файлу**:
   ```bash
   chmod 600 .env
   ```
3. **Регулярно обновляйте систему и Docker**:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
4. **Настройте firewall**:
   ```bash
   sudo ufw enable
   sudo ufw allow ssh
   sudo ufw allow 443/tcp  # Для Telegram API
   ```
5. **Используйте сильные пароли SSH** или ключи вместо паролей
6. **Регулярно проверяйте логи** на наличие подозрительной активности

---

## Заключение

Поздравляем! Вы успешно установили и настроили Fail2Ban Telegram Bot на своем сервере.

Теперь вы будете получать уведомления в Telegram о всех попытках несанкционированного доступа к вашему серверу.

**Полезные ссылки:**
- [Документация Fail2Ban](https://fail2ban.readthedocs.io/)
- [Документация Docker](https://docs.docker.com/)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [GitHub репозиторий](https://github.com/anrulev/fail2ban-telegram-bot)

**Обратная связь:**
Если у вас есть предложения по улучшению документации или вы нашли ошибку, пожалуйста, создайте issue на GitHub.
