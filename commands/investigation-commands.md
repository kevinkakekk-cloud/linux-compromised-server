
# Linux Investigation Commands

## System Reconnaissance

### Identify current user
whoami

### Identify user permissions and groups
id

## Authentication Log Analysis

### Count failed password attempts
grep -c "Failed password" ~/auth.log

### Extract attacking IP addresses
grep "Failed password" ~/auth.log | grep -oE 'from [0-9.]+'

### Count unique IP addresses
grep "Failed password" ~/auth.log | grep -oE 'from [0-9.]+' | sort | uniq -c | sort -rn

### Identify successful logins
grep "Accepted" ~/auth.log

### Identify privileged activity
grep "sudo" ~/auth.log

## SSH Hardening

### Validate SSH configuration
sudo sshd -t

### Check SSH service
sudo systemctl status ssh --no-pager

## Firewall

### Check firewall status
sudo ufw status verbose

## Patch Management

### Check available updates
apt list --upgradable
