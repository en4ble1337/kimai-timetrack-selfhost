# Kimai Time Tracking - Complete Docker Deployment Guide

> **Production-ready deployment guide for Kimai 2 on Ubuntu 22.04 LXC with Docker**

A comprehensive, battle-tested guide for deploying Kimai time tracking application using Docker Compose. This guide includes all common pitfalls and their solutions.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Detailed Installation Steps](#detailed-installation-steps)
- [Configuration](#configuration)
- [Reverse Proxy Setup (Nginx Proxy Manager)](#reverse-proxy-setup-nginx-proxy-manager)
- [Troubleshooting](#troubleshooting)
- [Maintenance](#maintenance)
- [Backup and Restore](#backup-and-restore)
- [Security Best Practices](#security-best-practices)

---

## Overview

**What is Kimai?**
Kimai is a free, open-source time tracking application designed for freelancers, agencies, and organizations of all sizes.

**Deployment Stack:**
- **Application**: Kimai 2 (Apache variant)
- **Database**: MySQL 8.3
- **Container Runtime**: Docker with Docker Compose
- **Platform**: Ubuntu 22.04 LXC

**Architecture:**
```
Internet/LAN → Nginx Proxy Manager → Kimai Container → MySQL Container
                 (Optional)              (Port 8001)      (Internal)
```

---

## Prerequisites

### System Requirements

- Ubuntu 22.04 LXC container (or similar Debian-based system)
- Minimum 2GB RAM (4GB recommended)
- 10GB available disk space
- Docker and Docker Compose installed
- Static IP address configured
- Root or sudo access

### Network Requirements

- Static IP configured on LXC (example: `10.1.30.150/24`)
- Gateway configured (example: `10.1.30.1`)
- Port 8001 accessible from your network
- (Optional) Nginx Proxy Manager for domain access

---

## Quick Start

For experienced users who want to deploy immediately:

```bash
# 1. Create project directory
mkdir -p ~/kimai/{config,plugins,backups} && cd ~/kimai

# 2. Create .env file (update passwords!)
cat > .env << 'EOF'
DATABASE_NAME=kimai
DATABASE_USER=kimaiuser
DATABASE_PASSWORD=SecureKimai2024Pass
DATABASE_ROOT_PASSWORD=SecureRoot2024Pass
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=SecureAdmin2024Pass
TZ=America/New_York
EOF

chmod 600 .env

# 3. Create local.yaml
cat > config/local.yaml << 'EOF'
framework:
    trusted_hosts:
        - 'localhost'
        - '127.0.0.1'
        - '10.1.30.150'
        - 'time.example.com'
    trusted_proxies: '10.0.0.0/8,172.16.0.0/12,192.168.0.0/16'
EOF

# 4. Create docker-compose.yml
cat > docker-compose.yml << 'EOF'
services:
  sqldb:
    image: mysql:8.3
    container_name: kimai-db
    volumes:
      - mysql_data:/var/lib/mysql
    environment:
      - MYSQL_DATABASE=${DATABASE_NAME}
      - MYSQL_USER=${DATABASE_USER}
      - MYSQL_PASSWORD=${DATABASE_PASSWORD}
      - MYSQL_ROOT_PASSWORD=${DATABASE_ROOT_PASSWORD}
      - TZ=${TZ}
    command: --default-storage-engine innodb
    restart: unless-stopped
    healthcheck:
      test: mysqladmin -p$$MYSQL_ROOT_PASSWORD ping -h localhost
      interval: 20s
      start_period: 10s
      timeout: 10s
      retries: 3
    networks:
      - kimai-network

  kimai:
    image: kimai/kimai2:apache
    container_name: kimai-app
    depends_on:
      sqldb:
        condition: service_healthy
    volumes:
      - kimai_data:/opt/kimai/var/data
      - ./plugins:/opt/kimai/var/plugins
      - ./config/local.yaml:/opt/kimai/config/packages/local.yaml:ro
    ports:
      - "8001:8001"
    environment:
      - ADMINMAIL=${ADMIN_EMAIL}
      - ADMINPASS=${ADMIN_PASSWORD}
      - DATABASE_URL=mysql://${DATABASE_USER}:${DATABASE_PASSWORD}@sqldb/${DATABASE_NAME}?charset=utf8mb4&serverVersion=8.3.0
      - TZ=${TZ}
      - memory_limit=512M
    restart: unless-stopped
    networks:
      - kimai-network

volumes:
  mysql_data:
    driver: local
  kimai_data:
    driver: local

networks:
  kimai-network:
    driver: bridge
EOF

# 5. Deploy
docker compose up -d

# 6. Watch logs
docker compose logs -f kimai
```

**Access**: `http://10.1.30.150:8001`
**Login**: Email from .env / Password from .env

---

## Detailed Installation Steps

### Step 1: Verify Docker Installation

```bash
# Check Docker version
docker --version
# Expected: Docker version 20.10.x or higher

# Check Docker Compose
docker compose version
# Expected: Docker Compose version 2.x.x or higher

# If not installed:
sudo apt update
sudo apt install -y docker.io docker-compose-plugin
sudo systemctl enable docker
sudo systemctl start docker

# Add your user to docker group (optional, to run without sudo)
sudo usermod -aG docker $USER
# Log out and back in for this to take effect
```

### Step 2: Create Project Structure

```bash
# Create main directory
mkdir -p ~/kimai
cd ~/kimai

# Create subdirectories
mkdir -p config plugins backups

# Verify structure
tree -L 1
# Should show: config/ plugins/ backups/
```

### Step 3: Create Environment Configuration

**Important: Password Requirements**
- ⚠️ **DO NOT use `@` symbol in database passwords** - it breaks MySQL connection string parsing
- ✅ Use alphanumeric + special chars: `!#$%&*+-=?_`
- ✅ Minimum 16 characters recommended
- ⚠️ Admin password (ADMINPASS) can use any characters

```bash
cat > .env << 'EOF'
# Database Configuration
DATABASE_NAME=kimai
DATABASE_USER=kimaiuser
DATABASE_PASSWORD=SecureKimai2024Pass
DATABASE_ROOT_PASSWORD=SecureRoot2024Pass

# Kimai Admin Configuration
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=SecureAdmin2024Pass

# Timezone (see: https://www.php.net/manual/en/timezones.php)
TZ=America/New_York
EOF

# Secure the file
chmod 600 .env

# Verify
cat .env
```

**⚠️ Critical: Change all passwords before deployment!**

### Step 4: Create Trusted Hosts Configuration

This file solves the "Untrusted Host" error that occurs without proper configuration.

```bash
cat > config/local.yaml << 'EOF'
framework:
    trusted_hosts:
        - 'localhost'
        - '127.0.0.1'
        - '10.1.30.150'           # Your LXC IP
        - 'time.example.com'      # Your domain (if using reverse proxy)
    trusted_proxies: '10.0.0.0/8,172.16.0.0/12,192.168.0.0/16'
EOF
```

**Update the following:**
- Replace `10.1.30.150` with your actual LXC static IP
- Replace `time.example.com` with your actual domain (or remove if not using)

### Step 5: Create Docker Compose Configuration

```bash
cat > docker-compose.yml << 'EOF'
services:
  sqldb:
    image: mysql:8.3
    container_name: kimai-db
    volumes:
      - mysql_data:/var/lib/mysql
    environment:
      - MYSQL_DATABASE=${DATABASE_NAME}
      - MYSQL_USER=${DATABASE_USER}
      - MYSQL_PASSWORD=${DATABASE_PASSWORD}
      - MYSQL_ROOT_PASSWORD=${DATABASE_ROOT_PASSWORD}
      - TZ=${TZ}
    command: --default-storage-engine innodb
    restart: unless-stopped
    healthcheck:
      test: mysqladmin -p$$MYSQL_ROOT_PASSWORD ping -h localhost
      interval: 20s
      start_period: 10s
      timeout: 10s
      retries: 3
    networks:
      - kimai-network

  kimai:
    image: kimai/kimai2:apache
    container_name: kimai-app
    depends_on:
      sqldb:
        condition: service_healthy
    volumes:
      - kimai_data:/opt/kimai/var/data
      - ./plugins:/opt/kimai/var/plugins
      - ./config/local.yaml:/opt/kimai/config/packages/local.yaml:ro
    ports:
      - "8001:8001"
    environment:
      - ADMINMAIL=${ADMIN_EMAIL}
      - ADMINPASS=${ADMIN_PASSWORD}
      - DATABASE_URL=mysql://${DATABASE_USER}:${DATABASE_PASSWORD}@sqldb/${DATABASE_NAME}?charset=utf8mb4&serverVersion=8.3.0
      - TZ=${TZ}
      - memory_limit=512M
    restart: unless-stopped
    networks:
      - kimai-network

volumes:
  mysql_data:
    driver: local
  kimai_data:
    driver: local

networks:
  kimai-network:
    driver: bridge
EOF
```

### Step 6: Deploy Kimai

```bash
# Pull Docker images (first time only, may take several minutes)
docker compose pull

# Start services
docker compose up -d

# Monitor startup logs
docker compose logs -f
```

**What to watch for in logs:**
1. ✅ MySQL: "ready for connections" 
2. ✅ Kimai: "Cache for the prod environment was successfully cleared"
3. ✅ Apache: "Apache/2.4.x configured -- resuming normal operations"

Press `Ctrl+C` to exit log view (containers keep running).

### Step 7: Verify Installation

```bash
# Check container status
docker compose ps

# Expected output:
# NAME        IMAGE                 STATUS         PORTS
# kimai-app   kimai/kimai2:apache   Up (healthy)   0.0.0.0:8001->8001/tcp
# kimai-db    mysql:8.3             Up (healthy)   3306/tcp

# Test database connection
docker compose exec sqldb mysql -u${DATABASE_USER} -p${DATABASE_PASSWORD} -e "SHOW DATABASES;"

# Test web access from LXC
curl -I http://localhost:8001
# Expected: HTTP/1.1 302 Found (redirect to login)
```

### Step 8: Access Kimai

**URL**: `http://10.1.30.150:8001` (replace with your IP)

**Default Credentials**:
- Email: Value from `.env` `ADMIN_EMAIL`
- Password: Value from `.env` `ADMIN_PASSWORD`

**First Login Steps**:
1. Login with credentials from `.env`
2. You'll be prompted to change your password (recommended)
3. Complete initial setup wizard
4. Configure your organization settings

---

## Configuration

### Customizing Kimai Settings

Edit `config/local.yaml` to customize Kimai behavior:

```yaml
framework:
    trusted_hosts:
        - 'localhost'
        - '127.0.0.1'
        - '10.1.30.150'
        - 'time.example.com'
    trusted_proxies: '10.0.0.0/8,172.16.0.0/12,192.168.0.0/16'

kimai:
    timesheet:
        rounding:
            default:
                days: [monday, tuesday, wednesday, thursday, friday, saturday, sunday]
                begin: 15    # Round start time to nearest 15 minutes
                end: 15      # Round end time to nearest 15 minutes
                duration: 0
                mode: default
    
    defaults:
        customer:
            timezone: America/New_York
            country: US
            currency: USD
```

After editing, restart Kimai:

```bash
docker compose restart kimai
docker compose exec kimai /opt/kimai/bin/console cache:clear --env=prod
```

### Installing Plugins

Kimai supports plugins for extended functionality.

```bash
# Example: Download a plugin
cd ~/kimai/plugins
# Place plugin files here (follow plugin-specific instructions)

# Clear cache and install
docker compose exec kimai /opt/kimai/bin/console cache:clear --env=prod
docker compose exec kimai /opt/kimai/bin/console kimai:bundle:PLUGINNAME:install
docker compose restart kimai
```

### Changing Passwords

**Admin User Password:**
```bash
docker compose exec kimai /opt/kimai/bin/console kimai:user:password admin NewSecurePassword123
```

**Database Passwords:**
```bash
# Stop containers
docker compose down

# Edit .env with new passwords
nano .env

# Remove old database volume (CAUTION: Backup first!)
docker volume rm kimai_mysql_data

# Recreate with new passwords
docker compose up -d
```

---

## Reverse Proxy Setup (Nginx Proxy Manager)

### Prerequisites

- Nginx Proxy Manager running (example: `10.1.30.100`)
- Domain name configured (example: `time.example.com`)
- DNS A record pointing to your proxy server

### NPM Configuration

**1. Add Proxy Host in NPM:**

**Details Tab:**
- Domain Names: `time.example.com`
- Scheme: `http`
- Forward Hostname/IP: `10.1.30.150`
- Forward Port: `8001`
- Cache Assets: ✅ Enabled
- Block Common Exploits: ✅ Enabled
- Websockets Support: ✅ Enabled

**SSL Tab:**
- SSL Certificate: Request New Let's Encrypt Certificate
- Force SSL: ✅ Enabled
- HTTP/2 Support: ✅ Enabled
- HSTS Enabled: ✅ Enabled

**2. Update Kimai Trusted Hosts:**

```bash
cd ~/kimai

# Edit local.yaml to add your domain
nano config/local.yaml
```

Add your domain to `trusted_hosts`:

```yaml
framework:
    trusted_hosts:
        - 'localhost'
        - '127.0.0.1'
        - '10.1.30.150'
        - 'time.example.com'    # Your domain
```

**3. Restart Kimai:**

```bash
docker compose restart kimai
```

**4. Test Access:**
- HTTP: `http://time.example.com` → should redirect to HTTPS
- HTTPS: `https://time.example.com` → should load Kimai

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "Untrusted Host" Error

**Symptom:**
```
BadRequestHttpException: "Untrusted Host \"10.1.30.150\""
```

**Solution:**
1. Verify `config/local.yaml` exists and contains your IP/domain
2. Ensure file is mounted in `docker-compose.yml`
3. Restart containers:
   ```bash
   docker compose down
   docker compose up -d
   ```

#### Issue 2: Database Connection Failed

**Symptom:**
```
php_network_getaddresses: getaddrinfo failed: Name or service not known
```

**Cause:** Password contains `@` symbol, breaking MySQL connection string

**Solution:**
1. Edit `.env` and change passwords (avoid `@` symbol)
2. Recreate with clean volumes:
   ```bash
   docker compose down -v
   docker compose up -d
   ```

#### Issue 3: Container Won't Start

**Diagnosis:**
```bash
docker compose logs kimai
docker compose logs sqldb
```

**Common Causes:**
- Port 8001 already in use
- Insufficient disk space
- Permission issues

**Solutions:**
```bash
# Check port usage
sudo lsof -i :8001

# Check disk space
df -h

# Fix permissions
sudo chown -R $USER:$USER ~/kimai

# Try different port
# Edit docker-compose.yml: "8002:8001"
```

#### Issue 4: "Invalid Credentials" on Login

**Solution:**
```bash
# Check .env for correct password
cat .env | grep ADMIN_PASSWORD

# Reset admin password
docker compose exec kimai /opt/kimai/bin/console kimai:user:password admin NewPassword123
```

#### Issue 5: Slow Performance

**Causes:**
- Insufficient memory
- Cache not optimized

**Solutions:**
```bash
# Clear and warm cache
docker compose exec kimai /opt/kimai/bin/console cache:clear --env=prod
docker compose exec kimai /opt/kimai/bin/console cache:warmup --env=prod

# Increase memory limit in docker-compose.yml
# Change: memory_limit=512M to memory_limit=1024M
docker compose down
docker compose up -d
```

#### Issue 6: 502 Bad Gateway (Behind Reverse Proxy)

**Diagnosis:**
```bash
# Check if Kimai is running
docker compose ps

# Test direct access
curl http://10.1.30.150:8001
```

**Solutions:**
- Verify proxy forwards to correct IP:port
- Check trusted_proxies in local.yaml
- Ensure both containers are healthy

---

## Maintenance

### Viewing Logs

```bash
# All services
docker compose logs -f

# Kimai only
docker compose logs -f kimai

# Last 50 lines
docker compose logs kimai | tail -n 50

# Search for errors
docker compose logs kimai | grep -i error
```

### Updating Kimai

```bash
# Backup first (see Backup section)

# Pull latest image
docker compose pull

# Recreate containers
docker compose down
docker compose up -d

# Clear cache
docker compose exec kimai /opt/kimai/bin/console cache:clear --env=prod
docker compose exec kimai /opt/kimai/bin/console cache:warmup --env=prod

# Check version
docker compose exec kimai cat /opt/kimai/version.txt
```

### Restarting Services

```bash
# Restart all
docker compose restart

# Restart Kimai only
docker compose restart kimai

# Restart database only
docker compose restart sqldb

# Full stop and start
docker compose down
docker compose up -d
```

### Resource Monitoring

```bash
# Container resource usage
docker stats

# Disk usage
docker system df -v

# Volume sizes
docker volume ls
docker volume inspect kimai_mysql_data
docker volume inspect kimai_kimai_data
```

### Cleaning Up

```bash
# Remove stopped containers
docker container prune

# Remove unused images
docker image prune -a

# Remove unused volumes (CAREFUL!)
docker volume prune

# Full cleanup (WARNING: removes all unused Docker resources)
docker system prune -a --volumes
```

---

## Backup and Restore

### Manual Backup

**Database Backup:**
```bash
# Create backup directory
mkdir -p ~/kimai/backups

# Backup database
docker compose exec sqldb mysqldump \
  -u${DATABASE_USER} \
  -p${DATABASE_PASSWORD} \
  ${DATABASE_NAME} \
  > backups/kimai_db_$(date +%Y%m%d_%H%M%S).sql

# Verify backup
ls -lh backups/
```

**Full Backup (Database + Files):**
```bash
# Stop containers
docker compose stop

# Backup volumes
docker run --rm \
  -v kimai_mysql_data:/source:ro \
  -v ~/kimai/backups:/backup \
  ubuntu tar czf /backup/mysql_data_$(date +%Y%m%d).tar.gz -C /source .

docker run --rm \
  -v kimai_kimai_data:/source:ro \
  -v ~/kimai/backups:/backup \
  ubuntu tar czf /backup/kimai_data_$(date +%Y%m%d).tar.gz -C /source .

# Start containers
docker compose start

# Backup configuration
tar czf ~/kimai/backups/config_$(date +%Y%m%d).tar.gz \
  ~/kimai/.env \
  ~/kimai/docker-compose.yml \
  ~/kimai/config/
```

### Automated Backup Script

```bash
cat > ~/kimai/backup.sh << 'EOF'
#!/bin/bash
BACKUP_DIR=~/kimai/backups
DATE=$(date +%Y%m%d_%H%M%S)
cd ~/kimai

# Create backup directory
mkdir -p $BACKUP_DIR

# Backup database
docker compose exec -T sqldb mysqldump \
  -ukimaiuser \
  -pSecureKimai2024Pass \
  kimai > $BACKUP_DIR/kimai_db_$DATE.sql

# Compress old backups
gzip $BACKUP_DIR/kimai_db_$DATE.sql

# Delete backups older than 30 days
find $BACKUP_DIR -name "kimai_db_*.sql.gz" -mtime +30 -delete

echo "Backup completed: $BACKUP_DIR/kimai_db_$DATE.sql.gz"
EOF

chmod +x ~/kimai/backup.sh

# Test backup
~/kimai/backup.sh
```

**Schedule with Cron:**
```bash
# Edit crontab
crontab -e

# Add daily backup at 2 AM
0 2 * * * /root/kimai/backup.sh >> /root/kimai/backups/backup.log 2>&1
```

### Restore from Backup

**Database Restore:**
```bash
# Stop Kimai (keep database running)
docker compose stop kimai

# Restore database
docker compose exec -T sqldb mysql \
  -u${DATABASE_USER} \
  -p${DATABASE_PASSWORD} \
  ${DATABASE_NAME} < backups/kimai_db_20241125_120000.sql

# Start Kimai
docker compose start kimai
```

**Full Restore:**
```bash
# Stop all containers
docker compose down

# Remove old volumes
docker volume rm kimai_mysql_data kimai_kimai_data

# Recreate volumes
docker volume create kimai_mysql_data
docker volume create kimai_kimai_data

# Restore volumes
docker run --rm \
  -v kimai_mysql_data:/target \
  -v ~/kimai/backups:/backup \
  ubuntu tar xzf /backup/mysql_data_20241125.tar.gz -C /target

docker run --rm \
  -v kimai_kimai_data:/target \
  -v ~/kimai/backups:/backup \
  ubuntu tar xzf /backup/kimai_data_20241125.tar.gz -C /target

# Start containers
docker compose up -d
```

---

## Security Best Practices

### 1. Strong Passwords

- ✅ Use minimum 16 characters
- ✅ Mix uppercase, lowercase, numbers, special characters
- ✅ Avoid `@` in database passwords
- ✅ Use password manager
- ❌ Don't reuse passwords

### 2. File Permissions

```bash
# Secure .env file
chmod 600 ~/kimai/.env

# Secure config directory
chmod 700 ~/kimai/config

# Secure backup directory
chmod 700 ~/kimai/backups
```

### 3. Network Security

**Firewall Configuration (UFW):**
```bash
# Install UFW
sudo apt install ufw

# Allow SSH (important!)
sudo ufw allow 22/tcp

# Allow Kimai only from local network
sudo ufw allow from 10.1.30.0/24 to any port 8001

# Enable firewall
sudo ufw enable

# Check status
sudo ufw status
```

**If using reverse proxy:**
```bash
# Only allow connections from proxy server
sudo ufw allow from 10.1.30.100 to any port 8001
```

### 4. Regular Updates

```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Update Docker images (monthly)
cd ~/kimai
docker compose pull
docker compose down
docker compose up -d
```

### 5. HTTPS Only

- Always use reverse proxy with SSL/TLS
- Enable Force SSL in Nginx Proxy Manager
- Enable HSTS headers

### 6. Database Security

```bash
# Change default database port (optional)
# In docker-compose.yml, expose custom port:
# ports:
#   - "127.0.0.1:3307:3306"

# Never expose database directly to internet
```

### 7. Monitoring and Alerts

```bash
# Check failed login attempts
docker compose exec kimai /opt/kimai/bin/console kimai:user:list --failed-login

# Monitor container health
docker compose ps

# Set up monitoring (Uptime Kuma, Prometheus, etc.)
```

### 8. Backup Verification

```bash
# Test backup restoration regularly (quarterly)
# Use test environment, never production
```

---

## Additional Resources

### Official Documentation

- **Kimai**: https://www.kimai.org/documentation/
- **Docker Image**: https://hub.docker.com/r/kimai/kimai2
- **GitHub**: https://github.com/kimai/kimai
- **Forum**: https://github.com/kimai/kimai/discussions

### Useful Commands Reference

```bash
# Access Kimai container shell
docker compose exec kimai bash

# Access database shell
docker compose exec sqldb mysql -uroot -p${DATABASE_ROOT_PASSWORD}

# List all users
docker compose exec kimai /opt/kimai/bin/console kimai:user:list

# Create new user
docker compose exec kimai /opt/kimai/bin/console kimai:user:create \
  username user@example.com ROLE_USER password123

# Grant super admin role
docker compose exec kimai /opt/kimai/bin/console kimai:user:promote admin ROLE_SUPER_ADMIN

# Database migrations
docker compose exec kimai /opt/kimai/bin/console doctrine:migrations:migrate

# Check Kimai version
docker compose exec kimai cat /opt/kimai/version.txt

# View configuration
docker compose exec kimai /opt/kimai/bin/console debug:config kimai
```

---

## Summary

This guide covered:
- ✅ Complete installation from scratch
- ✅ All common errors and their solutions
- ✅ Password requirements and restrictions
- ✅ Trusted hosts configuration
- ✅ Reverse proxy setup
- ✅ Backup and restore procedures
- ✅ Security hardening
- ✅ Maintenance operations

**Key Lessons Learned:**
1. **Never use `@` in database passwords** - breaks MySQL connection string parsing
2. **Always configure trusted_hosts** via `local.yaml` - environment variables alone don't work
3. **Use `trusted_proxies` as string, not array** - Symfony configuration requirement
4. **Mount config file as read-only** - prevents accidental modifications
5. **Test database connection first** - catches password issues early
6. **Monitor logs during startup** - identifies configuration problems immediately

---

## Support and Contributing

**Found an issue?** Please open an issue on GitHub with:
- Your environment details
- Error messages from logs
- Steps to reproduce

**Want to improve this guide?** Pull requests welcome!

---

## License

This guide is provided as-is under MIT License. Kimai itself is licensed under AGPL-3.0.

---

**Last Updated**: November 2024  
**Tested Environment**: Ubuntu 22.04 LXC, Docker 24.x, Kimai 2.44.0
