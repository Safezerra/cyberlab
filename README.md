# cyberlab
Central cybersecurity lab archive: TryHackMe write-ups, Nmap/Linux cheatsheets, and 90-day ethical hacking journey.
# Cyber_Lab — Ethical Hacking & Cybersecurity Archive

Welcome to **Cyber_Lab**, my central public archive documenting my transition from zero to hands-on ethical hacking under the **SafeZerra / Mr.Semicolon** brand.

> **Timeline Note:** I started my 90-day ethical hacking roadmap on **20 August 2026** and completed the final milestone on **21 December 2026 (Calendar Day 124)**. Real learning doesn't always fit a neat calendar—consistency and hands-on documentation matter more than arbitrary deadlines.

---

## Completed Labs & CTF Rooms

| Room / Machine | Platform | Difficulty | Key Skills Practiced | Write-Up / Status |
| :--- | :--- | :--- | :--- | :--- |
| **Basic Pentesting** | TryHackMe | Easy | Nmap, Gobuster, SMB anonymous shares, SSH, `ssh2john` + John the Ripper, key permissions | [Full Write-Up](./writeups/tryhackme-basic-pentesting/README.md) |
| **Bounty Hacker** | TryHackMe | Easy | Recon, FTP/SSH enumeration, Linux privesc via GNU `tar` (GTFOBins) | Completed *(write-up coming soon)* |
| **Pickle Rick** | TryHackMe | Easy | Web enumeration, source inspection, reverse shells / command execution | Completed *(write-up coming soon)* |
| **Lian_Yu** | TryHackMe | Easy | Web fuzzing, steganography, encoding, Linux privilege escalation | Completed *(write-up coming soon)* |
| **Mr. Robot CTF** | TryHackMe | Medium | Enumeration, WordPress/web discovery, credential harvesting, privesc | Completed *(write-up coming soon)* |

---

## Repository Structure

```text
Cyber_Lab/
├── README.md                              # Main hub & completed rooms tracker
├── writeups/
│   └── tryhackme-basic-pentesting/
│       └── README.md                      # Sanitized, corrected Basic Pentesting report
├── cheatsheets/                           # Quick-reference notes (Nmap, Linux, etc.)
└── images/                                # Sanitized screenshots & architecture diagrams


Earlier Lab Setup Repositories
Before consolidating everything into Cyber_Lab, I documented my initial VirtualBox & Kali Linux networking environment in two standalone repositories:

cyber-lab-01-kali-virtualbox — Initial Kali Linux & VirtualBox lab setup.

cyber-lab-02-kali-virtualbox — Lab setup notes and network verification.

Core Focus & Tools
Recon & Scanning: Nmap, Gobuster, enum4linux, smbclient, Wireshark

Web & Exploitation: Burp Suite, Hydra, John the Ripper (ssh2john)

Systems & Environment: Kali Linux, Oracle VirtualBox (NAT, Host-Only, Internal networks), Windows host

Next Focus Areas: Deep-dive Linux Privilege Escalation, Python for security automation, and independent Easy-to-Medium machines

Disclaimer
All write-ups, commands, and methodologies in this repository are strictly for educational purposes and were performed solely inside authorized, intentionally vulnerable lab environments (such as TryHackMe and local VirtualBox VMs). IP addresses are sanitized as <TARGET_IP>.

Connect
YouTube: [SafeZerra] https://www.youtube.com/@SafeZerra

GitHub: @Safezerra
