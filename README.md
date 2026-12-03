# Linux Web Server on AWS EC2

A hands-on Linux administration project: I launched an Ubuntu server on AWS EC2, secured it, hosted a website with Nginx, and automated backups with a Bash script and cron.

## What I built
- Launched an Ubuntu EC2 instance (free tier) and logged in with SSH key pair
- Configured a security group allowing only SSH (22) and HTTP (80)
- Created a non-root user (`devuser`) with sudo access
- Installed Nginx, enabled it with `systemctl`, and served a custom web page
- Hardened SSH: password login disabled (key-only) and root login disabled (`PermitRootLogin no`)
- Wrote a Bash backup script and scheduled it daily with cron
- Created a CloudWatch alarm for high CPU usage (above 70%)

## Tools
AWS EC2, CloudWatch, Ubuntu Linux, Nginx, OpenSSH, Bash, cron, systemctl

## Steps and commands

**1. Update system and create user**
```bash
sudo apt update && sudo apt upgrade -y
sudo adduser devuser
sudo usermod -aG sudo devuser
id devuser
```

**2. Install and start Nginx**
```bash
sudo apt install nginx -y
sudo systemctl enable --now nginx
systemctl status nginx
```

**3. Custom web page**
```bash
sudo nano /var/www/html/index.html
```

**4. SSH hardening**
```bash
sudo sshd -T | grep -E "passwordauthentication|permitrootlogin"
echo "PermitRootLogin no" | sudo tee /etc/ssh/sshd_config.d/10-hardening.conf
sudo sshd -t
sudo systemctl restart ssh
```

**5. Backup script (`backup.sh`)**
```bash
#!/bin/bash
SRC="/var/www/html"
DEST="$HOME/backups"
DATE=$(date +%F_%H-%M)
tar -czf "$DEST/web_backup_$DATE.tar.gz" "$SRC" 2>/dev/null
find "$DEST" -name "web_backup_*.tar.gz" -mtime +7 -delete
echo "Backup done: web_backup_$DATE.tar.gz"
```
```bash
mkdir ~/backups
chmod +x ~/backup.sh
```

**6. Schedule with cron (daily at 02:00 UTC)**
```bash
crontab -e
0 2 * * * /home/ubuntu/backup.sh >> /home/ubuntu/backup.log 2>&1
```

**7. CloudWatch alarm**
Alarm `linux-web-server-high-cpu`: triggers when average CPUUtilization is above 70% for 5 minutes.

## Problem and fix
**Problem:** The website timed out in the browser even though Nginx was running.
**Cause:** The security group had only the SSH (22) rule; HTTP (80) was not allowed.
**Fix:** Added an inbound rule for HTTP (port 80) in the security group.

## Screenshots

### Nginx default page
![Nginx page](nginx-page.png)

### My custom page
![Custom page](custom-page.png)

### Security group rules (SSH and HTTP)
![Security group](security-group.png)

### Cron job
![Crontab](crontab.png)

### CloudWatch alarm
![CloudWatch alarm](cloudwatch-alarm.png)

## What I learned
Launching and securing a Linux server, user and sudo management, managing services with systemctl, SSH hardening, automating tasks with cron, and troubleshooting a connectivity issue.

