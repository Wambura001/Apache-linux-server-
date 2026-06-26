# Apache-linux-server-
# Secure Remote Linux Server Deployment & Web Infrastructure

## 🌐 Project Overview
This repository contains the deployment documentation, system administration parameters, and configuration steps used to provision a live **Ubuntu Linux Server** environment. The server hosts a multi-page portal for the **Smart Computing Department at Kyungdong University**, serving traffic externally via a dedicated public routing layer.

The project demonstrates production-level competencies in remote service management, system daemon optimization, access control arrays, and secure data transit structures.

---

## 🛠️ Technical Stack & Frameworks
*   **Operating System:** Linux (Ubuntu Server Distribution).
*   **Hypervisor Interface:** Oracle VM VirtualBox.
*   **Web Server Engine:** Apache HTTP Server (`apache2`).
*   **Process Manager:** systemd Service Supervisor Core.
*   **Remote Management:** OpenSSH Server Daemon (`sshd`), SFTP (SSH File Transfer Protocol).
*   **Local UI Client:** FileZilla File Management Terminal, Google Chrome Developer Tools.

---

## ⚙️ Phase 1: Infrastructure Provisioning & Remote Console Access

### System Synchronization & OpenSSH Deployment
To enable headless administration of the virtualized platform over external network rings, local package matrices were synchronized and an encrypted remote management layer was deployed:

```bash
# Update the local advanced package index mapping
sudo apt update -y

# Install the secure shell network daemon utilities
sudo apt install openssh-server -y

# Bind the systemd daemon to initialize and persist across cold hardware boots
sudo systemctl start ssh
sudo systemctl enable ssh
```

### Secure Filesystem Ingestion via SFTP
With remote command execution active, direct asset injection into raw server environments was securely handled. **SFTP (SSH File Transfer Protocol)** connections were opened via FileZilla to establish an encrypted data transit stream, authenticating and transferring frontend web folder contents securely into the unprivileged administrative home path (`/home/og/`):

[Local Machine Filesystem] ---- (Encrypted Port 22 Stream) ----> FileZilla SFTP ----> [Remote Ubuntu Target Path]
---

## ⚙️ Phase 2: Apache Daemon Lifecycle & Web Directory Security

### Runtime Administration via Systemd Control Groups
The public web delivery services are run via the **Apache2 HTTP Server daemon**. Ongoing runtime health parameters, task boundaries, and execution diagnostics are continuously queried using system resource controllers:

```bash
# Audit service vitality, control trees, and immediate kernel logs
sudo systemctl status apache2
```
*   **Process Tracking Validation:** Main parent process structures (`PID 1955`) successfully span operational worker threads (`PIDs 1999, 2000`) partitioned cleanly under system control slice groups (`/system.slice/apache2.service`).

### Web Root Directory Permission Hardening
To prevent unauthorized system modification or directory traversal exploits, ownership flags over Apache's deployment directories were securely updated to isolate administrative controls under the default web runtime profile:

```bash
# Shift structural directory ownership to the standard web process handler profile
sudo chown -R www-data:www-data /var/www/html/website/

# Lock down execution bounds (Directories: 755 / File Assets: 644)
find /var/www/html/website/ -type d -exec chmod 755 {} \;
find /var/www/html/website/ -type f -exec chmod 644 {} \;
```

---

## 🛡️ Staging Status & Secure Production Roadmap

### Current Deployment Environment (Staging Phase)
The application resolves across the public IP interface address `59.30.16.38/website/` over **HTTP (Port 80)**. Browsers currently label the connection as **"Not Secure"** because the data payload travels unencrypted over the open network.

### Planned Enterprise Upgrades for Public Launch
To transition this environment into an enterprise-grade secure production platform, the following infrastructure rollout is planned:

[User Link Action] -> [DNS Target Resolution] -> [Port 443 Firewall Entry] -> [SSL Cryptographic Handshake] -> [Secure Payload Delivery]
1.  **DNS Zone Forwarding Allocation:** Assign an official FQDN domain pointer (e.g., `smartcomputing.kdu.ac.kr`) pointing directly to the static public gateway routing array (`59.30.16.38`) using an external DNS A-Record.
2.  **Cryptographic SSL Certificate Provisioning:** Use `certbot` utilities to request, verify, and pull down cryptographically signed SSL/TLS certificates from the **Let's Encrypt** public Certificate Authority.
3.  **Virtual Host Architecture Optimization:** Modify the system site deployment manifest (`/etc/apache2/sites-available/website.conf`) to block cleartext transmission, bind traffic to **HTTPS (Port 443)**, and auto-upgrade user request protocols:
    ```apache
    <VirtualHost *:80>
        ServerName smartcomputing.kdu.ac.kr
        Redirect permanent / https://kdu.ac.kr
    </VirtualHost>

    <VirtualHost *:443>
        ServerName smartcomputing.kdu.ac.kr
        DocumentRoot /var/www/html/website
        SSLEngine on
        SSLCertificateFile /etc/letsencrypt/live/smartcomputing.kdu.ac.kr/fullchain.pem
        SSLCertificateKeyFile /etc/letsencrypt/live/smartcomputing.kdu.ac.kr/privkey.pem
    </VirtualHost>
    ```
4.  **Automated Renewal Integration:** Establish persistent system automated cron jobs to test and renew the 90-day cryptographic lifecycles automatically without requiring human intervention.
<img width="911" height="323" alt="image" src="https://github.com/user-attachments/assets/699c263a-5f26-41be-9fb9-80dea672594c" />
<img width="1910" height="963" alt="image" src="https://github.com/user-attachments/assets/add49df4-dff3-4ea0-9970-64a1032c2d8b" />
<img width="1021" height="633" alt="image" src="https://github.com/user-attachments/assets/47e5b7a6-5ec4-4df1-a717-84bad32b4a00" />
