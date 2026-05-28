# Security of Operating Systems and Networks

> **Module:** 7COM1012 – Operating Systems and Networks  
> **Assignment:** CW2 | **Score:** 82/100  
> **Year:** 2025/26  
> **University:** University of Hertfordshire

---

## 📋 Overview

This project assesses and implements security controls for **Net-Tech**, an SME seeking to harden its operating system and network infrastructure against common cyber threats. Using a controlled virtualised test environment, the project covers user account management, memory protection, network monitoring, packet analysis, scripting automation, and web server security.

---

## 🛠️ Tech Stack & Tools

| Category | Technology / Tool |
|---|---|
| Attacker OS | Kali Linux |
| Target OS | Ubuntu Linux |
| Hypervisor | Oracle VirtualBox |
| Web Server | Apache2 |
| Database | MariaDB |
| Scripting | Bash |
| Packet Analysis | Wireshark |
| Network Scanning | Nmap |
| Firewall | UFW (Uncomplicated Firewall) |
| Memory Protection | ASLR (Address Space Layout Randomisation) |
| DoS Mitigation | TCP SYN Cookies |

---

## 🏗️ Architecture

```
Host Machine
    └── Oracle VirtualBox (Hypervisor)
            ├── Ubuntu Server VM  (Target)
            │       ├── Apache2 + MariaDB + PHP
            │       ├── UFW Firewall (ports 22, 80, 443)
            │       ├── ASLR enabled
            │       ├── TCP SYN Cookies enabled
            │       └── Users: superuser (admin), standard user
            │
            └── Kali Linux VM  (Attacker / Security Testing)
                    ├── Nmap (network scanning)
                    └── Wireshark (packet capture)
```

---

## ⚙️ Key Implementations

### 1. User Account Management
```bash
# Create a standard user
sudo adduser standarduser

# Create a superuser / admin
sudo adduser adminuser
sudo usermod -aG sudo adminuser

# View user records
cat /etc/passwd
```

### 2. File & Directory Permissions
```bash
# Assign web server ownership
sudo chown -R www-data:www-data /var/www/html

# Set restrictive permissions
sudo chmod -R 755 /var/www/html
```

### 3. Memory Protection – ASLR
```bash
# Verify ASLR is enabled (value should be 2)
cat /proc/sys/kernel/randomize_va_space

# Enable ASLR permanently
echo 2 | sudo tee /proc/sys/kernel/randomize_va_space
```

### 4. DoS Mitigation – SYN Cookies
```bash
# Enable TCP SYN cookies
sudo sysctl -w net.ipv4.tcp_syncookies=1

# Persist across reboots
echo "net.ipv4.tcp_syncookies = 1" | sudo tee -a /etc/sysctl.conf
```

### 5. Firewall Configuration (UFW)
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 'Apache Full'
sudo ufw enable
sudo ufw status verbose
```

### 6. Network Scanning with Nmap
```bash
# Discover open ports and running services
nmap -sV -p- <target-ip>
```

### 7. Network Monitoring
```bash
# Monitor active network connections
netstat -an | grep ESTABLISHED
ss -tulnp
```

### 8. Packet Capture – Wireshark
- Captured HTTP POST requests to `userinfo.php` on a vulnerable test site (`testphp.vulnweb.com`)
- Demonstrated cleartext credential exposure over unencrypted HTTP
- Highlighted the need for HTTPS/TLS in all web communications

### 9. Bash Automation Script – Security Log Auditing
```bash
#!/bin/bash
# Security Log Audit Script
LOG_FILE="/var/log/auth.log"
REPORT_DIR="/var/reports"
REPORT_FILE="$REPORT_DIR/security_audit.txt"

# Validate log file existence
if [ ! -f "$LOG_FILE" ]; then
    echo "Log file not found: $LOG_FILE"
    exit 1
fi

# Generate audit report
mkdir -p "$REPORT_DIR"
echo "=== Security Audit Report ===" > "$REPORT_FILE"
echo "Generated: $(date)" >> "$REPORT_FILE"
grep -i "failed\|invalid\|error" "$LOG_FILE" >> "$REPORT_FILE"
echo "Audit complete. Report saved to $REPORT_FILE"
```

---

## 🔒 Security Topics Covered

- **CIA Triad** – Confidentiality, Integrity, Availability
- **STRIDE Threat Model** – Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation of Privilege
- **Least Privilege Principle** – Standard vs. sudo/admin account separation
- **ASLR** – Buffer overflow and memory corruption mitigation
- **TCP SYN Cookies** – SYN flood / DoS attack prevention
- **Wireshark packet analysis** – Credential interception over HTTP
- **UFW firewall rules** – Network perimeter control
- **Bash scripting** – Automated security log auditing
- **LAMP Stack security** – Apache, MariaDB, PHP hardening

---

## 📊 Mitigation Strategies

| Identified Threat | Mitigation Strategy |
|---|---|
| Buffer overflow attacks | ASLR, stack protection, regular patching |
| Unauthorised access | Strong authentication, least privilege enforcement |
| Network-based attacks | Firewall rules, restrict open ports |
| Denial-of-Service attacks | SYN cookies, traffic monitoring |
| Misconfigured services | Regular vulnerability scanning with Nmap |
| Cleartext credential exposure | Enforce HTTPS / TLS across all web services |

---

## 📁 Project Structure

```
.
├── README.md
├── report/
│   └── Security_of_operating_systems_and_networks.docx
└── scripts/
    └── security_audit.sh       # Bash log auditing script
```

---

## ⚖️ Legal & Ethical Considerations

- All testing conducted in an **isolated virtual environment** — no live/production systems targeted
- Compliant with the **Computer Misuse Act 1990** (UK)
- Aligned with **GDPR / Data Protection Act 2018** for customer data handling
- Followed **Rules of Engagement (RoE)** for ethical security testing
- Adheres to **BCS Code of Conduct** for professional responsibility

---

## 🚀 Future Recommendations

- Deploy SSL/TLS certificates (e.g., via Certbot / Let's Encrypt) to eliminate HTTP cleartext exposure
- Implement an Intrusion Detection System (IDS) such as Snort or Fail2ban
- Schedule automated security audits via cron jobs
- Conduct regular penetration testing and vulnerability scanning
- Provide security awareness training for all staff

---

## 📚 Key References

- Jangam & Muntala (2024) – Defence-in-depth strategy for enterprise security
- Liu et al. (2023) – Buffer overflow detection and mitigation (RISC-V)
- Lamdakkar et al. (2024) – Next-generation firewalls and best practices
- Yampolskiy et al. (2021) – CIA Triad in system security contexts

Full Harvard-style references are provided in the assignment report.

---

## 📄 Licence

This project was submitted as academic coursework at the **University of Hertfordshire**. Not intended for commercial use.
