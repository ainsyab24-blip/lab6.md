# Vulnerability Analysis (Lab 6)

**Name:** Ainsya Batrisya binti Abdullah
**Student ID:** 52215125921

---

## Lab A: Nmap

### 1.0 Start server

![Start server](images/1.0-start-server.png)
![Nmap scan of localhost](images/1.0-nmap-localhost.png)
![Nmap options](images/1.0-nmap-options.png)

### What is the output?

Running `nmap -p 8000 localhost` shows that the host is up (latency about 0.0001s, since it's my own machine) and that port 8000/tcp is open. Nmap guesses the service as `http-alt` from the port number. This is the Python HTTP server I started with `python3 -m http.server 8000`.

| Option | Output | Difference |
|--------|--------|------------|
| Default | `8000/tcp open http-alt` | Port state and a generic service name guessed from the port number |
| `-sV` | `8000/tcp open http SimpleHTTPServer 0.6` | Probes the port to identify the actual software and version. It took longer |
| `-v` | Initiating SYN Stealth Scan, discovered open port 8000/tcp, and packets sent/received | More detail about what the scan is doing, but the same open port result |
| `-sT` | `8000/tcp open http-alt` | Same result, but it uses a full TCP connection instead of a SYN scan. It is easier to detect and log on the target |

### 1.1 Scanning another site

![Scanning another site](images/1.1-scanning-another-site.png)

---

## Lab B: Metasploit

![Metasploit console](images/labB-msfconsole.png)
![Metasploit portscan/syn](images/labB-portscan-syn.png)

**Is it the same as the result in nmap?**

Yes, the result is the same: both nmap and Metasploit's SYN scanner found port 8000 open on 127.0.0.1, because both send a SYN packet and treat a SYN/ACK reply as open without completing the handshake. The difference is in the detail: nmap also shows the service name (`http-alt`) and, with `-sV`, the software version (SimpleHTTPServer 0.6), while Metasploit only reports that the port is open.

---

## Lab C

### 1. packet1.pcap

![packet1 analysis](images/labC-packet1.png)

**Flag:** `SUCTF2023{ai_is_cool}`

### 2. packet2.pcap

![Club Tux document](images/labC-packet2-doc.png)
![packet2 analysis](images/labC-packet2-analysis.png)

**Flag:** `SUCTF2023{EXMACHINAAVA}`

### 3. Nmap Output

![searchsploit vsftpd, openssh, apache](images/labC-searchsploit-1.png)
![searchsploit apache, ms17-010](images/labC-searchsploit-2.png)

### Questions

#### 1. What can an attacker do with each port?

| Port | Service | What could an attacker do? |
|------|---------|----------------------------|
| 21/tcp | FTP (vsftpd 2.3.4) | Anonymous login, read, upload, or even delete files. Brute force credentials, capture plaintext credentials, and trigger a known backdoor. |
| 22/tcp | SSH (OpenSSH 5.3) | List valid usernames, brute force passwords, log in with stolen credentials, and tunnel traffic. |
| 80/tcp | HTTP (Apache 2.2.8) | Probe the web application, find admin pages, and find leaked configuration. |
| 139/tcp | NetBIOS-SSN | List hostnames, users and shares, and attempt null-session access. |
| 445/tcp | SMB (Windows 7) | Execute code remotely, access and modify shares, and move laterally across the network. |

#### 2. What vulnerabilities are likely present based on the version?

| Service | Vulnerability | Impact |
|---------|---------------|--------|
| vsftpd 2.3.4 | Backdoor command execution (CVE-2011-2523) | Remote command shell as root |
| OpenSSH 5.3 | Username enumeration (CVE-2018-15473) | Attacker confirms valid accounts, then brute forces them |
| Apache 2.2.8 | OPTIONS memory leak, "Optionsbleed" (CVE-2017-9798) | Information disclosure |
| Windows 7 | MS17-010 (CVE-2017-0144) | Unauthenticated remote code execution as SYSTEM |

#### 3. Which one is the highest risk and why?

Port 445 is the highest risk of all because it needs no authentication, leads to full compromise, is wormable, has reliable public exploits, and Windows 7 no longer receives security updates.

#### 4. What attack path can be built from this?

An attacker would start by scanning the target with Nmap to find the outdated services, then use the vsftpd 2.3.4 backdoor on port 21 to get a command shell on the Linux host. From there, they would steal stored credentials and use them over SSH to keep access, then move across the network to the Windows 7 machine and exploit MS17-010 (EternalBlue) on port 445 to gain SYSTEM-level control. Finally, they could dump password hashes, reach other systems and set up persistence.

#### 5. What should be the remediation?

The remediation should start with patching: replace vsftpd 2.3.4 with a current version from the official source, upgrade OpenSSH and Apache to supported releases, and apply MS17-010 or migrate off Windows 7 entirely. Next, reduce the attack surface by disabling anonymous FTP (or switching to SFTP), turning off SMBv1, closing unused ports, blocking 139 and 445 from untrusted networks, and segmenting the network. Finally, harden access with key-based SSH login, fail2ban and MFA, and keep the environment secure through regular vulnerability scans, patch management and monitoring.

### 4. Identify the OS

- **Image 1:** The OS is **Linux**. TTL = 64 is the default starting TTL for Linux systems, and a ping to localhost passes through no routers, so the value is not reduced.
- **Image 2:** The device is **Cisco IOS**. TTL = 255 is the default starting TTL for Cisco and other network equipment.
- **Image 3:** The OS is **Windows**. TTL = 128 is the default starting TTL for Windows, and the value is unchanged because the target is on the same local network.

### 5. Nessus file

![Nessus parsing and searchsploit](images/labC-nessus.png)

1. **What is the affected port number?**
   8009 (ajp13)

2. **What is the affected protocol?**
   AJP over TCP

3. **What is the CVSS score of the vulnerability found?**
   9.8 (Critical, CVSS v3.0)

4. **Can you find any exploit related to this vulnerability?**
   Yes. Public exploits exist in Exploit-DB: a Python PoC (EDB-48143) and a Metasploit module (EDB-49039). An unauthenticated attacker can read web application files, and if file upload is possible this can lead to remote code execution.

5. **Find CVE for this vulnerability.**
   CVE-2020-1938 (Ghostcat)
