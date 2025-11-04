# Detailed Installation Guide for Fail2Ban Telegram Bot on Dedicated Server

This guide will walk you through the complete installation and configuration process on a dedicated server from scratch.

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Preparing Telegram Bot](#preparing-telegram-bot)
3. [Server Preparation](#server-preparation)
4. [Installing Fail2Ban](#installing-fail2ban)
5. [Installing Docker and Docker Compose](#installing-docker-and-docker-compose)
6. [Installing the Bot](#installing-the-bot)
7. [Configuration and Launch](#configuration-and-launch)
8. [Testing](#testing)
9. [Setting up Autostart](#setting-up-autostart)
10. [Monitoring and Maintenance](#monitoring-and-maintenance)
11. [Updating the Bot](#updating-the-bot)
12. [Troubleshooting](#troubleshooting)

---

## System Requirements

### Minimum Requirements

- **OS**: Ubuntu 20.04/22.04, Debian 10/11, CentOS 7/8, or any Linux with Docker support
- **RAM**: 512 MB (1 GB recommended)
- **CPU**: 1 core (2 recommended)
- **Disk**: 2 GB free space
- **Network**: Internet access for Telegram API communication

### Required Software

- Git
- Docker (version 20.10+)
- Docker Compose (version 1.29+ or Docker Compose V2)
- Fail2Ban (version 0.10+)

---

## Preparing Telegram Bot

### 1. Creating a Bot

1. Open Telegram and find [@BotFather](https://t.me/BotFather)
2. Send command `/newbot`
3. Enter your bot name (e.g., `My Fail2Ban Monitor`)
4. Enter bot username (must end with `bot`, e.g., `my_fail2ban_bot`)
5. Save the received **token** (looks like `123456789:ABCDefGhIJKlmNoPQRsTUVwxyZ`)

### 2. Getting Chat ID

#### For private chat:

1. Find [@userinfobot](https://t.me/userinfobot) in Telegram
2. Send `/start` command
3. Bot will return your **Chat ID** (e.g., `123456789`)

#### For group chat:

1. Create a group in Telegram
2. Add your bot (created via @BotFather) to the group
3. Add [@RawDataBot](https://t.me/RawDataBot) to the group
4. In @RawDataBot message find `"chat":{"id":` and copy the ID value
5. Group ID will be negative (e.g., `-987654321`)
6. Remove @RawDataBot from the group

**Important**: If using a group, ensure your bot has permission to send messages.

---

## Server Preparation

### 1. Connecting to Server

```bash
ssh username@your-server-ip
```

### 2. System Update

#### Ubuntu/Debian:
```bash
sudo apt update && sudo apt upgrade -y
```

#### CentOS/RHEL:
```bash
sudo yum update -y
```

### 3. Installing Basic Tools

#### Ubuntu/Debian:
```bash
sudo apt install -y git curl wget nano htop net-tools
```

#### CentOS/RHEL:
```bash
sudo yum install -y git curl wget nano htop net-tools
```

---

## Installing Fail2Ban

### Ubuntu/Debian

```bash
# Install Fail2Ban
sudo apt install -y fail2ban

# Start and enable autostart
sudo systemctl start fail2ban
sudo systemctl enable fail2ban

# Check status
sudo systemctl status fail2ban
```

### CentOS/RHEL

```bash
# Install EPEL repository (if not already installed)
sudo yum install -y epel-release

# Install Fail2Ban
sudo yum install -y fail2ban fail2ban-systemd

# Start and enable autostart
sudo systemctl start fail2ban
sudo systemctl enable fail2ban

# Check status
sudo systemctl status fail2ban
```

### Basic Fail2Ban Configuration

1. Create local configuration file:

```bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

2. Edit configuration:

```bash
sudo nano /etc/fail2ban/jail.local
```

3. Find and modify the following parameters (optional):

```ini
[DEFAULT]
# Ban time (in seconds), -1 = forever
bantime = 3600

# Time window for counting attempts
findtime = 600

# Maximum retry attempts
maxretry = 5

[sshd]
enabled = true
port = ssh
logpath = /var/log/auth.log  # For Ubuntu/Debian
# logpath = /var/log/secure   # For CentOS/RHEL
```

4. Restart Fail2Ban:

```bash
sudo systemctl restart fail2ban
```

5. Check jail status:

```bash
sudo fail2ban-client status
```

### Setting Log File Permissions

Ensure Fail2Ban log file is readable:

```bash
# Check current permissions
ls -la /var/log/fail2ban.log

# If file doesn't exist, create it
sudo touch /var/log/fail2ban.log

# Set read permissions for all
sudo chmod 644 /var/log/fail2ban.log

# Or add Docker user to adm group (for Ubuntu/Debian)
sudo usermod -aG adm $USER
```

---

## Installing Docker and Docker Compose

### Installing Docker

#### Ubuntu/Debian (automatic script):

```bash
# Remove old versions (if any)
sudo apt remove -y docker docker-engine docker.io containerd runc

# Install Docker using official script
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add user to docker group
sudo usermod -aG docker $USER

# Apply changes (requires re-login)
newgrp docker

# Enable Docker autostart
sudo systemctl enable docker
sudo systemctl start docker
```

#### CentOS/RHEL:

```bash
# Remove old versions
sudo yum remove -y docker docker-common docker-selinux docker-engine

# Install dependencies
sudo yum install -y yum-utils device-mapper-persistent-data lvm2

# Add Docker repository
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

# Install Docker
sudo yum install -y docker-ce docker-ce-cli containerd.io

# Start Docker
sudo systemctl start docker
sudo systemctl enable docker

# Add user to docker group
sudo usermod -aG docker $USER
newgrp docker
```

### Verify Docker Installation

```bash
# Check version
docker --version

# Test run
docker run hello-world
```

You should see "Hello from Docker!" message.

### Installing Docker Compose

#### Method 1: Install Docker Compose V2 (recommended)

Docker Compose V2 is usually installed with Docker Desktop or can install as plugin:

```bash
# Install Docker Compose V2 as plugin
sudo apt install -y docker-compose-plugin
# or for CentOS/RHEL
sudo yum install -y docker-compose-plugin
```

Check:
```bash
docker compose version
```

#### Method 2: Install Docker Compose V1 (legacy)

```bash
# Download latest version
sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# Set executable permissions
sudo chmod +x /usr/local/bin/docker-compose

# Create symbolic link
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

Check:
```bash
docker-compose --version
```

---

## Installing the Bot

### 1. Cloning Repository

```bash
# Go to home directory
cd ~

# Clone repository
git clone https://github.com/anrulev/fail2ban-telegram-bot.git

# Enter project directory
cd fail2ban-telegram-bot
```

### 2. Verify Files

```bash
# View directory contents
ls -la

# Should have the following files:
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

## Configuration and Launch

### 1. Creating Configuration File

```bash
# Copy example configuration
cp .env.example .env

# Edit configuration
nano .env
```

### 2. Fill in Parameters

Insert the following content, replacing values with yours:

```ini
# Telegram bot token (from @BotFather)
TELEGRAM_BOT_TOKEN=123456789:ABCDefGhIJKlmNoPQRsTUVwxyZ

# Chat ID for notifications
TELEGRAM_CHAT_ID=123456789

# Log check interval in seconds (default: 60)
CHECK_INTERVAL=60

# Maximum alerts per check (default: 10)
MAX_ALERTS_PER_RUN=10

# Hostname (optional, auto-detected if not specified)
HOSTNAME=my-server-01

# Enable /status and /jails commands (requires fail2ban-client in container)
# Default: false
ENABLE_FAIL2BAN_STATUS=false
```

**Important**: Replace `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` with real values!

Save file: `Ctrl+O`, then `Enter`, then `Ctrl+X`

### 3. Verify Log Paths

Ensure Fail2Ban log path is correct:

```bash
# Check file exists
ls -la /var/log/fail2ban.log

# If file is elsewhere, find it:
sudo find /var/log -name "fail2ban.log"

# If in different location, update docker-compose.yml
```

### 4. Configure docker-compose.yml (optional)

If log file is elsewhere, edit `docker-compose.yml`:

```bash
nano docker-compose.yml
```

Change path in volumes section:

```yaml
volumes:
  - /var/log/fail2ban.log:/var/log/fail2ban.log:ro  # Change this path
  - ./logs:/app/logs
```

### 5. Launch Bot

#### Option 1: Using script (recommended)

```bash
# Set execute permissions
chmod +x run.sh

# Launch bot
./run.sh
```

#### Option 2: Manual launch

```bash
# Create logs directory
mkdir -p logs
chmod 755 logs

# Start container
docker-compose up -d --build
```

### 6. Verify Launch

```bash
# View container status
docker-compose ps

# Should see fail2ban-telegram-bot container with "Up" status

# View logs
docker-compose logs -f

# Press Ctrl+C to exit log view
```

---

## Testing

### 1. Test /start Command

1. Open Telegram
2. Find your bot (by username you created)
3. Send `/start` command
4. Bot should respond with welcome message and version

### 2. View Bot Logs

```bash
# View recent logs
docker logs fail2ban-telegram-bot --tail 50

# Continuous real-time log view
docker logs -f fail2ban-telegram-bot
```

### 3. Test Ban Notifications

Create test ban:

```bash
# Check available jails
sudo fail2ban-client status

# Create test ban (replace sshd with your jail name)
sudo fail2ban-client set sshd banip 192.168.1.100

# Check bot logs
docker logs fail2ban-telegram-bot --tail 20

# Should receive notification in Telegram

# Unban test IP
sudo fail2ban-client set sshd unbanip 192.168.1.100
```

### 4. Use Check Script

```bash
# Set execute permissions
chmod +x check_bot.sh

# Run check
./check_bot.sh
```

Script will check:
- Container status
- Errors in logs
- Access to Fail2Ban log file
- Environment variables

---

## Setting up Autostart

Container is already configured for automatic restart (`restart: unless-stopped` in docker-compose.yml).

### Verify Autostart

```bash
# Reboot server
sudo reboot

# After reboot, connect again
ssh username@your-server-ip

# Check container is running
docker ps | grep fail2ban-telegram-bot
```

### Additional systemd Setup (optional)

If you want to manage bot via systemd:

```bash
# Create systemd unit file
sudo nano /etc/systemd/system/fail2ban-telegram-bot.service
```

Insert:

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

**Important**: Replace `YOUR_USERNAME` with your username!

Activate service:

```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable autostart
sudo systemctl enable fail2ban-telegram-bot

# Manage service
sudo systemctl start fail2ban-telegram-bot
sudo systemctl stop fail2ban-telegram-bot
sudo systemctl restart fail2ban-telegram-bot
sudo systemctl status fail2ban-telegram-bot
```

---

## Monitoring and Maintenance

### View Logs

```bash
# Docker container logs
docker logs fail2ban-telegram-bot

# Last 100 lines
docker logs fail2ban-telegram-bot --tail 100

# Real-time
docker logs -f fail2ban-telegram-bot

# Bot logs (from file)
tail -f logs/fail2ban_bot.log

# Fail2Ban logs
sudo tail -f /var/log/fail2ban.log
```

### Resource Monitoring

```bash
# Container resource usage
docker stats fail2ban-telegram-bot

# Detailed container info
docker inspect fail2ban-telegram-bot
```

### Management Commands

```bash
# Stop bot
docker-compose stop

# Start bot
docker-compose start

# Restart bot
docker-compose restart

# Stop and remove container
docker-compose down

# Start with image rebuild
docker-compose up -d --build

# View status
docker-compose ps
```

### Log Rotation

Create logrotate configuration:

```bash
sudo nano /etc/logrotate.d/fail2ban-telegram-bot
```

Insert:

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

Test rotation:

```bash
sudo logrotate -f /etc/logrotate.d/fail2ban-telegram-bot
```

---

## Updating the Bot

### 1. Stop Current Version

```bash
cd ~/fail2ban-telegram-bot
docker-compose down
```

### 2. Get Updates

```bash
# Backup .env changes
cp .env .env.backup

# Get latest changes
git pull

# Restore .env (if overwritten)
mv .env.backup .env
```

### 3. Rebuild and Launch

```bash
# Rebuild image and start
docker-compose up -d --build

# Check logs
docker-compose logs -f
```

### Update Automation

Create update script:

```bash
nano ~/update-fail2ban-bot.sh
```

Insert:

```bash
#!/bin/bash
cd ~/fail2ban-telegram-bot
echo "Stopping bot..."
docker-compose down
echo "Getting updates..."
git pull
echo "Rebuilding and starting..."
docker-compose up -d --build
echo "Checking status..."
sleep 3
docker-compose ps
echo "Update complete!"
```

Set permissions:

```bash
chmod +x ~/update-fail2ban-bot.sh
```

Usage:

```bash
~/update-fail2ban-bot.sh
```

---

## Troubleshooting

### Issue: Bot doesn't send notifications

**Solution 1: Check token and Chat ID**

```bash
# Check environment variables in container
docker exec fail2ban-telegram-bot env | grep TELEGRAM

# Should see:
# TELEGRAM_BOT_TOKEN=your_token
# TELEGRAM_CHAT_ID=your_chat_id
```

If values are empty or incorrect, check `.env` file and restart bot.

**Solution 2: Check Telegram API access**

```bash
# Test connection to Telegram API from container
docker exec fail2ban-telegram-bot curl -s https://api.telegram.org/bot<YOUR_TOKEN>/getMe

# Replace <YOUR_TOKEN> with your token
```

Should return JSON with bot information.

**Solution 3: Check firewall**

```bash
# Check port 443 is open for outgoing connections
sudo iptables -L OUTPUT -n | grep 443

# Or test via telnet
telnet api.telegram.org 443
```

### Issue: Container won't start

**Solution 1: View errors**

```bash
# View Docker logs
docker logs fail2ban-telegram-bot

# View Docker events
docker events
```

**Solution 2: Check docker-compose.yml syntax**

```bash
# Validate configuration
docker-compose config

# Errors will be shown if any
```

**Solution 3: Check permissions**

```bash
# Check logs directory permissions
ls -la logs/

# Recreate directory with permissions if needed
rm -rf logs
mkdir -p logs
chmod 755 logs
```

### Issue: Fail2Ban log file access error

**Symptoms**: "Permission denied" or "File not found" in bot logs

**Solution 1: Check file exists**

```bash
# Check file
ls -la /var/log/fail2ban.log

# If missing
sudo systemctl restart fail2ban
sudo systemctl status fail2ban
```

**Solution 2: Set permissions**

```bash
# Set read permissions for all
sudo chmod 644 /var/log/fail2ban.log

# Verify
ls -la /var/log/fail2ban.log
```

**Solution 3: Add to group**

```bash
# Find file group
stat -c '%G' /var/log/fail2ban.log

# Add user to group (e.g., adm)
sudo usermod -aG adm $USER

# Re-login
exit
# Reconnect
ssh username@your-server-ip
```

**Solution 4: Use privileged mode (not recommended)**

Edit `docker-compose.yml`:

```yaml
services:
  fail2ban-bot:
    # ... existing settings ...
    privileged: true
```

Restart:

```bash
docker-compose down
docker-compose up -d
```

### Issue: /status and /jails commands don't work

**Reason**: By default these commands are disabled as they require `fail2ban-client` inside container.

**Solution**: Create extended image with installed fail2ban-client:

1. Create Dockerfile.status:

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

2. Build image:

```bash
docker build -t fail2ban-telegram-bot:extended -f Dockerfile.status .
```

3. Update docker-compose.yml:

```yaml
services:
  fail2ban-bot:
    image: fail2ban-telegram-bot:extended
    # build: .  # Comment this line
    # ... rest unchanged ...
    environment:
      - ENABLE_FAIL2BAN_STATUS=true
    volumes:
      - /var/log/fail2ban.log:/var/log/fail2ban.log:ro
      - /var/run/fail2ban/fail2ban.sock:/var/run/fail2ban/fail2ban.sock:ro
      - ./logs:/app/logs
```

4. Restart:

```bash
docker-compose down
docker-compose up -d
```

### Issue: High resource usage

**Solution**: Increase check interval in `.env`:

```ini
CHECK_INTERVAL=120  # Increased from 60 to 120 seconds
```

Restart bot:

```bash
docker-compose restart
```

### Issue: Bot doesn't send all bans

**Reason**: Too many bans at once, `MAX_ALERTS_PER_RUN` limit triggered.

**Solution**: Increase limit in `.env`:

```ini
MAX_ALERTS_PER_RUN=50  # Increased from 10 to 50
```

Or decrease check interval for more frequent sends:

```ini
CHECK_INTERVAL=30  # Decreased from 60 to 30 seconds
```

### Getting Help

If issue persists:

1. Collect diagnostic information:

```bash
# Create diagnostics file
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

2. Create issue on GitHub: https://github.com/anrulev/fail2ban-telegram-bot/issues
3. Attach diagnostics file (remove sensitive data!)

---

## Useful Commands

### Docker Management

```bash
# View all containers
docker ps -a

# View images
docker images

# Remove unused images and containers
docker system prune -a

# View Docker disk usage
docker system df
```

### Fail2Ban Management

```bash
# Status of all jails
sudo fail2ban-client status

# Status of specific jail
sudo fail2ban-client status sshd

# Unban IP
sudo fail2ban-client set sshd unbanip 1.2.3.4

# Ban IP
sudo fail2ban-client set sshd banip 1.2.3.4

# Restart Fail2Ban
sudo systemctl restart fail2ban

# Check configuration
sudo fail2ban-client -d
```

### Backup

```bash
# Create configuration backup
tar -czf fail2ban-bot-backup-$(date +%Y%m%d).tar.gz \
  ~/.fail2ban-telegram-bot/.env \
  ~/.fail2ban-telegram-bot/logs

# Restore
tar -xzf fail2ban-bot-backup-20250101.tar.gz -C ~/
```

---

## Security Recommendations

1. **Use unprivileged user** - don't run bot as root
2. **Restrict .env file access**:
   ```bash
   chmod 600 .env
   ```
3. **Regularly update system and Docker**:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
4. **Configure firewall**:
   ```bash
   sudo ufw enable
   sudo ufw allow ssh
   sudo ufw allow 443/tcp  # For Telegram API
   ```
5. **Use strong SSH passwords** or keys instead of passwords
6. **Regularly check logs** for suspicious activity

---

## Conclusion

Congratulations! You've successfully installed and configured Fail2Ban Telegram Bot on your server.

Now you'll receive Telegram notifications about all unauthorized access attempts to your server.

**Useful Links:**
- [Fail2Ban Documentation](https://fail2ban.readthedocs.io/)
- [Docker Documentation](https://docs.docker.com/)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [GitHub Repository](https://github.com/anrulev/fail2ban-telegram-bot)

**Feedback:**
If you have suggestions for improving documentation or found an error, please create an issue on GitHub.
