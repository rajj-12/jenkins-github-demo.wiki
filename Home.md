# Operating System Hardening Guide
## Ubuntu/Linux Server Security Configuration

## Table of Contents
1. [[USB Storage Disable](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#1-usb-storage-disable)](#1-usb-storage-disable)
2. [[Filesystem Hardening](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#2-filesystem-hardening)](#2-filesystem-hardening)
3. [[System Updates](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#3-system-updates)](#3-system-updates)
4. [[AppArmor Configuration](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#4-apparmor-configuration)](#4-apparmor-configuration)
5. [[GRUB Security](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#5-grub-security)](#5-grub-security)
6. [[Kernel Hardening](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#6-kernel-hardening)](#6-kernel-hardening)
7. [[Core Dumps Management](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#7-core-dumps-management)](#7-core-dumps-management)
8. [[Login Banners](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#8-login-banners)](#8-login-banners)
9. [[Service Hardening](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#9-service-hardening)](#9-service-hardening)
10. [[Firewall Configuration](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#10-firewall-configuration)](#10-firewall-configuration)
11. [[Time Synchronization](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#11-time-synchronization)](#11-time-synchronization)
12. [[Cron Access Control](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#12-cron-access-control)](#12-cron-access-control)
13. [[Network Security](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#13-network-security)](#13-network-security)
14. [[SSH Hardening](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#14-ssh-hardening)](#14-ssh-hardening)
15. [[Sudo Configuration](https://claude.ai/chat/83db557c-f94e-4274-a01c-52b1b9a5235f#15-sudo-configuration)](#15-sudo-configuration)

## Overview

This document provides comprehensive procedures for hardening Ubuntu/Linux operating systems to meet security compliance requirements. These configurations enhance OS-level security by implementing defense-in-depth strategies across multiple system components.

**Purpose:** Establish baseline security controls for production Linux servers

**Scope:** Operating system hardening including kernel, filesystem, network stack, and access controls

**Target Systems:** Ubuntu 22.04 LTS and compatible Debian-based distributions

## Prerequisites

- Root or sudo access to the target system
- Active internet connection for package updates
- System backup completed before implementation
- Understanding of potential service disruptions during configuration

## Security Objectives

- Minimize attack surface by disabling unnecessary services and features
- Implement access controls and authentication hardening
- Configure secure network parameters and firewall rules
- Enable auditing and monitoring capabilities
- Apply kernel-level security enhancements

---

## 1. USB Storage Disable

Disable USB storage devices to prevent unauthorized data transfer.

```bash
# Check if USB storage module is loaded
lsmod | grep usb_storage

# Get module information
modinfo usb-storage

# Test blacklist (dry run)
modprobe -n -v usb-storage

# Blacklist USB storage
echo "install usb-storage /bin/false" | sudo tee /etc/modprobe.d/usb_storage.conf
echo "blacklist usb-storage" | sudo tee -a /etc/modprobe.d/usb_storage.conf

# Verify configuration
modprobe -n -v usb-storage

# Update initramfs
sudo update-initramfs -u
```

---

## 2. Filesystem Hardening

### 2.1 Secure /tmp Mount

```bash
# Unmask tmp.mount service
sudo systemctl unmask tmp.mount

# Configure /tmp with security options
sudo nano /etc/fstab
```

Add the following line:
```
tmpfs /tmp tmpfs defaults,rw,nosuid,nodev,noexec,relatime,size=2G 0 0
```

```bash
# Apply changes
sudo systemctl daemon-reload
sudo systemctl start tmp.mount

# Verify
findmnt -nk /tmp
```

### 2.2 Secure /dev/shm

```bash
# Check current mount
findmnt -nk /dev/shm

# Edit fstab
sudo nano /etc/fstab
```

Add the following line:
```
tmpfs /dev/shm tmpfs defaults,rw,nosuid,nodev,noexec,relatime 0 0
```

```bash
# Remount with new options
sudo mount -o remount,noexec /dev/shm

# Verify
findmnt -nk /dev/shm
```

### 2.3 Secure /home

```bash
# Edit fstab
sudo nano /etc/fstab
```

Add the following line:
```
/home /home none bind,nodev,nosuid 0 0
```

```bash
# Apply changes
sudo mount -a

# Verify
findmnt -nk /home
```

---

## 3. System Updates

```bash
# Check package policy
apt-cache policy

# List APT keys
apt-key list

# Perform distribution upgrade
apt dist-upgrade
```

---

## 4. AppArmor Configuration

### 4.1 Install AppArmor

```bash
# Install AppArmor
apt install apparmor apparmor-utils

# Verify installation
/bin/dpkg -s apparmor 2>&1 | /bin/grep -E '(Status:|not installed)'
```

### 4.2 Enable AppArmor at Boot

```bash
# Edit GRUB configuration
sudo nano /etc/default/grub
```

Locate `GRUB_CMDLINE_LINUX` and modify:
- If empty: `GRUB_CMDLINE_LINUX="apparmor=1 security=apparmor"`
- If parameters exist: `GRUB_CMDLINE_LINUX="existing_param apparmor=1 security=apparmor"`

```bash
# Update GRUB
sudo update-grub

# Reboot system
sudo reboot

# Verify AppArmor is active
cat /proc/cmdline
```

Expected: `apparmor=1` and `security=apparmor` should appear in output.

### 4.3 Enforce AppArmor Profiles

```bash
# Enable enforcement for all profiles
sudo aa-enforce /etc/apparmor.d/*

# Check AppArmor status
apparmor_status
```

---

## 5. GRUB Security

### 5.1 Create GRUB Password

```bash
# Generate password hash
grub-mkpasswd-pbkdf2

# Create authentication file
sudo nano /etc/grub.d/40_custom_auth
```

Add the following content:
```bash
#!/bin/sh
exec tail -n +3 $0
# This file provides authentication for GRUB
set superusers="grubadmin"
password_pbkdf2 grubadmin [PASTE_YOUR_HASH_HERE]
```

```bash
# Make executable
sudo chmod 755 /etc/grub.d/40_custom_auth
```

### 5.2 Allow Unrestricted Boot

```bash
# Edit Linux boot entry configuration
sudo nano /etc/grub.d/10_linux
```

Find `CLASS="..."` (around line 30) and modify:
```
CLASS="--class gnu-linux --class gnu --class os --unrestricted"
```

```bash
# Update GRUB
sudo update-grub

# Verify configuration
grep -E "set superusers|password_pbkdf2" /boot/grub/grub.cfg
```

### 5.3 Secure GRUB Configuration File

```bash
# Check permissions
ls -l /boot/grub/grub.cfg

# Set proper ownership and permissions
sudo chown root:root /boot/grub/grub.cfg
sudo chmod 600 /boot/grub/grub.cfg
```

---

## 6. Kernel Hardening

### 6.1 Enable Address Space Layout Randomization (ASLR)

```bash
# Set ASLR configuration
echo "kernel.randomize_va_space = 2" | sudo tee /etc/sysctl.d/60-kernel_sysctl.conf

# Apply immediately
sudo sysctl -w kernel.randomize_va_space=2

# Verify
sysctl kernel.randomize_va_space
grep -r "kernel.randomize_va_space" /etc/sysctl.conf /etc/sysctl.d/
```

---

## 7. Core Dumps Management

### 7.1 Disable Core Dumps

```bash
# Configure limits
sudo nano /etc/security/limits.conf
```

Add at the bottom:
```
* hard core 0
root hard core 0
```

```bash
# Create dedicated configuration file
echo "* hard core 0" | sudo tee /etc/security/limits.d/99-disable-core-dumps.conf

# Configure sysctl
echo "fs.suid_dumpable = 0" | sudo tee /etc/sysctl.d/60-fs_sysctl.conf

# Apply immediately
sudo sysctl -w fs.suid_dumpable=0
sudo sysctl -p /etc/sysctl.d/60-fs_sysctl.conf
```

### 7.2 Verify Configuration

```bash
# Check sysctl setting
sysctl fs.suid_dumpable
# Expected: fs.suid_dumpable = 0

# Open new shell and check limits
ulimit -Hc
# Expected: 0
```

### 7.3 Disable Apport (Ubuntu)

```bash
# Edit Apport configuration
sudo nano /etc/default/apport
```

Change `enabled=1` to `enabled=0`

```bash
# Stop and mask Apport service
systemctl stop apport.service
systemctl mask apport.service
```

---

## 8. Login Banners

### 8.1 Configure Console Banner

```bash
# Create issue banner
echo "Authorized uses only. All activity may be monitored and reported." > /etc/issue

# Verify
cat /etc/issue
```

### 8.2 Configure SSH Banner

```bash
# Edit SSH configuration
sudo nano /etc/ssh/sshd_config
```

Find and modify:
```
Banner /etc/issue.net
```

```bash
# Restart SSH service
sudo systemctl restart sshd
```

### 8.3 Disable MOTD Components

```bash
# Navigate to MOTD directory
cd /etc/update-motd.d/

# Disable unnecessary MOTD scripts
sudo chmod -x 00-header              # Removes "Welcome to Ubuntu" line
sudo chmod -x 10-help-text           # Removes Documentation links
sudo chmod -x 50-motd-news           # Removes Ubuntu news/promotions
sudo chmod -x 50-landscape-sysinfo   # Hides system load, memory, IP
sudo chmod -x 80-livepatch           # Removes Livepatch status
sudo chmod -x 90-updates-available   # Hides updates message
sudo chmod -x 91-release-upgrade     # Removes release upgrade notice
sudo chmod -x 91-contract-ua-esm-status  # Hides Ubuntu Pro messages

# Clear MOTD file
sudo truncate -s 0 /etc/motd

# Create hushlogin for current user
touch ~/.hushlogin
```

---

## 9. Service Hardening

### 9.1 Disable Rsync Service

```bash
# Stop and mask rsync
systemctl stop rsync.service
systemctl mask rsync.service
```

### 9.2 Remove Insecure Services

```bash
# Remove telnet
sudo apt purge telnet

# Remove FTP
sudo apt purge ftp
```

---

## 10. Firewall Configuration

### 10.1 Configure UFW

```bash
# Allow specific load balancer traffic
sudo ufw allow from 10.16.0.0/16 to any port 3002 comment 'Allow LB Traffic'

# Deny port 3002 from all other sources
sudo ufw deny 3002

# Set default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Enable firewall
sudo ufw enable

# Verify status
sudo ufw status verbose
```

### 10.2 Advanced UFW Rules

```bash
# Unmask and enable UFW service
sudo systemctl unmask ufw.service
sudo systemctl enable ufw

# Allow loopback traffic
sudo ufw allow in on lo
sudo ufw allow out on lo

# Block spoofed loopback traffic
sudo ufw deny in from 127.0.0.0/8
sudo ufw deny in from ::1

# DNS configuration
sudo ufw deny in 53
sudo ufw allow out to any port 53
sudo ufw allow out to any port 853

# Allow HTTP/HTTPS for updates
sudo ufw allow out http
sudo ufw allow out https

# Allow NTP for time synchronization
sudo ufw allow out ntp

# Allow MongoDB (if needed)
sudo ufw allow out 27017/tcp

# Verify configuration
sudo ufw status verbose
```

---

## 11. Time Synchronization

```bash
# Update package list
sudo apt update

# Install systemd-timesyncd
sudo apt install systemd-timesyncd -y

# Create configuration directory
sudo mkdir -p /etc/systemd/timesyncd.conf.d/

# Create configuration file
sudo bash -c 'cat << EOF > /etc/systemd/timesyncd.conf.d/60-timesyncd.conf
[Time]
NTP=169.254.169.123
FallbackNTP=0.amazon.pool.ntp.org 1.amazon.pool.ntp.org 2.amazon.pool.ntp.org
EOF'

# Enable and restart service
sudo systemctl enable systemd-timesyncd
sudo systemctl restart systemd-timesyncd

# Verify synchronization
timedatectl timesync-status
```

---

## 12. Cron Access Control

### 12.1 Secure Cron Directories

```bash
# Secure crontab
chown root:root /etc/crontab
chmod og-rwx /etc/crontab

# Secure cron directories
chown root:root /etc/cron.hourly/
chmod og-rwx /etc/cron.hourly/

chown root:root /etc/cron.daily/
chmod og-rwx /etc/cron.daily/

chown root:root /etc/cron.weekly/
chmod og-rwx /etc/cron.weekly/

chown root:root /etc/cron.monthly/
chmod og-rwx /etc/cron.monthly/

chown root:root /etc/cron.d/
chmod og-rwx /etc/cron.d/
```

### 12.2 Configure Cron Access

```bash
# Create and secure cron.allow
sudo touch /etc/cron.allow
sudo chown root:root /etc/cron.allow
sudo chmod 640 /etc/cron.allow

# Secure cron.deny if it exists
if [ -e "/etc/cron.deny" ]; then
  sudo chown root:root /etc/cron.deny
  sudo chmod 640 /etc/cron.deny
fi

# Verify
ls -l /etc/cron.allow
```

### 12.3 Configure AT Access

```bash
# Determine appropriate group
grep -q '^daemon:' /etc/group && l_group="daemon" || l_group="root"

# Create and secure at.allow
sudo touch /etc/at.allow
sudo chown root:"$l_group" /etc/at.allow
sudo chmod 640 /etc/at.allow

# Secure at.deny if it exists
if [ -e "/etc/at.deny" ]; then
  sudo chown root:"$l_group" /etc/at.deny
  sudo chmod 640 /etc/at.deny
fi

# Verify
ls -l /etc/at.allow
```

---

## 13. Network Security

### 13.1 Disable IPv6 (Optional)

```bash
# Edit sysctl configuration
sudo nano /etc/sysctl.d/99-sysctl.conf
```

Add these lines:
```
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```

```bash
# Apply immediately
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1

# Apply all sysctl settings
sudo sysctl -p

# Verify (no output means IPv6 is disabled)
ip addr | grep inet6

# Reboot for complete effect
sudo reboot
```

### 13.2 Disable IP Forwarding

```bash
# Create configuration file
sudo bash -c 'cat << EOF > /etc/sysctl.d/60-net-forwarding.conf
net.ipv4.ip_forward = 0
net.ipv6.conf.all.forwarding = 0
EOF'

# Apply configuration
sudo sysctl -p /etc/sysctl.d/60-net-forwarding.conf
sudo sysctl -w net.ipv4.route.flush=1
sudo sysctl -w net.ipv6.route.flush=1

# Verify
grep -r "net.ipv4.ip_forward" /etc/sysctl.conf /etc/sysctl.d/*.conf
```

### 13.3 Enable TCP SYN Cookies

```bash
# Add TCP SYN cookies protection
sudo bash -c 'echo "net.ipv4.tcp_syncookies = 1" >> /etc/sysctl.d/60-net-forwarding.conf'

# Apply configuration
sudo sysctl -p /etc/sysctl.d/60-net-forwarding.conf

# Verify
cat /proc/sys/net/ipv4/tcp_syncookies
```

### 13.4 Disable IPv6 Router Advertisements

```bash
# Add configuration
sudo bash -c 'cat << EOF >> /etc/sysctl.d/60-net-forwarding.conf
net.ipv6.conf.all.accept_ra = 0
net.ipv6.conf.default.accept_ra = 0
EOF'

# Apply configuration
sudo sysctl -p /etc/sysctl.d/60-net-forwarding.conf
sudo sysctl -w net.ipv6.route.flush=1

# Verify
sysctl net.ipv6.conf.all.accept_ra net.ipv6.conf.default.accept_ra
```

### 13.5 Disable ICMP Redirects

```bash
# Disable sending redirects
sudo bash -c 'cat << EOF >> /etc/sysctl.d/60-net-forwarding.conf
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
EOF'

# Apply configuration
sudo sysctl -p /etc/sysctl.d/60-net-forwarding.conf
sudo sysctl -w net.ipv4.route.flush=1

# Verify
sysctl net.ipv4.conf.all.send_redirects net.ipv4.conf.default.send_redirects
```

### 13.6 Disable ICMP Redirect Acceptance

```bash
# Add configuration
sudo bash -c 'cat << EOF >> /etc/sysctl.d/60-net-forwarding.conf
# IPv4 Redirect Acceptance
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
EOF'

# Apply configuration
sudo sysctl -p /etc/sysctl.d/60-net-forwarding.conf
sudo sysctl -w net.ipv4.route.flush=1

# Verify
sysctl net.ipv4.conf.all.accept_redirects
```

### 13.7 Disable Secure ICMP Redirects

```bash
# Add configuration
sudo bash -c 'cat << EOF >> /etc/sysctl.d/60-net-forwarding.conf
net.ipv4.conf.all.secure_redirects = 0
net.ipv4.conf.default.secure_redirects = 0
EOF'

# Apply configuration
sudo sysctl -p /etc/sysctl.d/60-net-forwarding.conf
sudo sysctl -w net.ipv4.route.flush=1

# Verify
sysctl net.ipv4.conf.all.secure_redirects net.ipv4.conf.default.secure_redirects
```

### 13.8 Enable Reverse Path Filtering

```bash
# Add configuration
sudo bash -c 'cat << EOF >> /etc/sysctl.d/60-net-forwarding.conf
# Enable Reverse Path Filtering
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
EOF'

# Apply configuration
sudo sysctl -p /etc/sysctl.d/60-net-forwarding.conf
sudo sysctl -w net.ipv4.route.flush=1

# Verify
sysctl net.ipv4.conf.all.rp_filter net.ipv4.conf.default.rp_filter
```

### 13.9 Disable Source Route Acceptance

```bash
# Add configuration
sudo bash -c 'cat << EOF >> /etc/sysctl.d/60-net-forwarding.conf
# Disable IPv4 Source Route Acceptance
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
EOF'

# Apply configuration
sudo sysctl -p /etc/sysctl.d/60-net-forwarding.conf
sudo sysctl -w net.ipv4.route.flush=1

# Verify
sysctl net.ipv4.conf.all.accept_source_route net.ipv4.conf.default.accept_source_route
```

### 13.10 Enable Martian Packet Logging

```bash
# Add configuration
sudo bash -c 'cat << EOF >> /etc/sysctl.d/60-net-forwarding.conf
# Log Martian (Suspicious) Packets
net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.default.log_martians = 1
EOF'

# Apply configuration
sudo sysctl -p /etc/sysctl.d/60-net-forwarding.conf
sudo sysctl -w net.ipv4.route.flush=1

# Verify
sysctl net.ipv4.conf.all.log_martians net.ipv4.conf.default.log_martians
```

---

## 14. SSH Hardening

### 14.1 Secure SSH Configuration Files

```bash
# Set ownership and permissions for sshd_config
chown root:root /etc/ssh/sshd_config
chmod u-x,og-rwx /etc/ssh/sshd_config

# Secure configuration directory files
if [ -d /etc/ssh/sshd_config.d ]; then
  chown root:root /etc/ssh/sshd_config.d/*
  chmod u-x,og-rwx /etc/ssh/sshd_config.d/*
fi
```

### 14.2 Configure SSH Security Parameters

```bash
# Edit SSH configuration
sudo nano /etc/ssh/sshd_config
```

Add or modify these lines:
```
LoginGraceTime 60
LogLevel INFO
MaxAuthTries 4
MaxSessions 10
MaxStartups 10:30:20
PermitRootLogin no
AllowUsers ubuntu us-equities
ClientAliveInterval 300
ClientAliveCountMax 3
```

### 14.3 Validate and Apply Configuration

```bash
# Test configuration
sudo sshd -t

# If no errors, restart SSH service
sudo systemctl restart ssh

# Verify settings
sudo sshd -T | grep -i logingracetime
```

---

## 15. Sudo Configuration

### 15.1 Enable PTY and Logging

```bash
# Create hardening configuration (validates syntax)
sudo visudo -f /etc/sudoers.d/99-pty-hardening
```

Add these lines:
```
Defaults use_pty
Defaults logfile="/var/log/sudo.log"
Defaults timestamp_timeout=5
```

### 15.2 Clean Up Conflicting Settings

```bash
# Check for conflicting settings
sudo grep -r '!use_pty' /etc/sudoers /etc/sudoers.d/
```

If any results are found, edit those files and remove the `!use_pty` directive.

---

## Verification and Final Steps

### System-wide Verification Commands

```bash
# Verify PAM password quality
grep -P -- 'pam_pwquality\.so' /usr/share/pam-configs/*

# Review all sysctl settings
sysctl -a | grep -E "ipv4|ipv6|kernel"

# Check AppArmor status
apparmor_status

# Review UFW rules
sudo ufw status numbered

# Check SSH configuration
sudo sshd -T | head -50

# Review sudo logs
tail -f /var/log/sudo.log
```

### Post-Implementation Checklist

After completing all hardening steps, verify the following:

- [ ] System boots successfully without errors
- [ ] SSH access works with configured users only
- [ ] Required services are running and accessible
- [ ] Firewall rules allow necessary traffic
- [ ] Time synchronization is active
- [ ] AppArmor profiles are enforced
- [ ] Core dumps are disabled
- [ ] Network parameters are applied
- [ ] GRUB is password protected
- [ ] All verification commands pass
- [ ] System logs show no critical errors
- [ ] Backup of original configurations retained

---

## Maintenance and Monitoring

### Regular Tasks

1. **Weekly:** Review sudo and auth logs for suspicious activity
2. **Monthly:** Verify security configurations remain in place after updates
3. **Quarterly:** Review and update firewall rules as needed
4. **After Updates:** Re-verify critical settings (GRUB, kernel parameters)

### Log Locations

- Sudo activity: `/var/log/sudo.log`
- Authentication: `/var/log/auth.log`
- System logs: `/var/log/syslog`
- Kernel messages: `/var/log/kern.log`
- UFW logs: `/var/log/ufw.log`

### Monitoring Commands

```bash
# Check failed login attempts
grep "Failed password" /var/log/auth.log | tail -20

# Monitor sudo usage
tail -f /var/log/sudo.log

# Review firewall blocks
grep -i "UFW BLOCK" /var/log/ufw.log | tail -20

# Check for suspicious martian packets
grep -i "martian" /var/log/kern.log

# Monitor AppArmor denials
grep -i "apparmor" /var/log/syslog | grep -i "denied"
```

---

## Rollback Procedures

If issues arise, use these procedures to rollback specific changes:

### Restore SSH Configuration

```bash
sudo cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
sudo systemctl restart ssh
```

### Disable UFW (Emergency Only)

```bash
sudo ufw disable
```

### Reset Sysctl Parameters

```bash
sudo rm /etc/sysctl.d/60-*.conf
sudo sysctl --system
```

### Restore GRUB Configuration

```bash
sudo rm /etc/grub.d/40_custom_auth
sudo update-grub
```

---

## Troubleshooting

### Common Issues

**Issue:** Cannot SSH after hardening  
**Solution:** Check AllowUsers directive includes your username, verify firewall allows SSH port

**Issue:** System performance degraded  
**Solution:** Review /tmp size allocation, check if necessary services were disabled

**Issue:** Applications fail after filesystem hardening  
**Solution:** Temporarily mount /tmp with exec permission to identify if noexec is causing issues

**Issue:** Time synchronization fails  
**Solution:** Verify NTP servers are reachable, check firewall allows NTP traffic

---

## Compliance Mapping

This hardening guide addresses requirements from multiple security frameworks:

- **CIS Benchmark:** Ubuntu Linux 22.04 LTS Level 1 & 2
- **NIST SP 800-53:** Multiple control families (AC, CM, SC, SI)
- **PCI DSS:** Requirements 2.2, 2.3, 8.1, 8.2
- **ISO 27001:** A.9, A.12, A.13 controls

---

## Notes and Best Practices

### Implementation Guidelines

- **Test First:** Always implement hardening in a development/staging environment before production
- **Backup Everything:** Create system snapshots or backups before making changes
- **Document Changes:** Maintain records of all modifications for audit and troubleshooting
- **Staged Rollout:** Apply changes in phases rather than all at once
- **Monitor Impact:** Watch system and application performance after each change

### Important Considerations

- Configuration changes may require system reboots to take full effect
- Some hardening measures may impact application compatibility
- Maintain backups of original configuration files (append `.bak` to originals)
- Review logs regularly after implementation to identify any issues
- Keep security configurations updated with system patches and security advisories
- Test disaster recovery procedures after hardening implementation

### Security Trade-offs

- Disabling USB storage prevents convenient data transfers but blocks potential data exfiltration
- Strict filesystem permissions enhance security but may complicate troubleshooting
- Aggressive network filtering improves security posture but requires careful rule management
- SSH hardening reduces attack surface but may impact automation tools