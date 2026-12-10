# TryHackMe Rooms — CTF Write-ups & Pentesting Notes

A collection of hands-on Capture The Flag (CTF) write-ups documenting my learning journey on **TryHackMe**. Each room has its own folder and README so that the methodology, tools, findings, and defensive lessons are easy to navigate and maintain.

## Repository Structure

```text
TryHackMe_Rooms/
├── README.md
├── Brute-It/
│   └── README.md
├── Brooklyn-Nine-Nine/
│   └── README.md
├── Bounty-Hacker/
│   └── README.md
├── VulnNet-Active/
│   └── README.md
├── VulnNet-Endgame/
│   └── README.md
└── RootMe/
    └── README.md
```

## Completed Rooms

| Room | Main Topics | Write-up |
|---|---|---|
| Brute It | Web enumeration, password auditing, SSH keys, Linux privilege escalation | [Open write-up](Brute-It/README.md) |
| Brooklyn Nine-Nine | FTP, steganography, Linux privilege escalation | [Open write-up](Brooklyn-Nine-Nine/README.md) |
| Bounty Hacker | FTP, SSH authentication, Linux privilege escalation | [Open write-up](Bounty-Hacker/README.md) |
| VulnNet: Active | SMB, Active Directory, Kerberoasting, AS-REP roasting | [Open write-up](VulnNet-Active/README.md) |
| VulnNet: Endgame | Web enumeration, vulnerability chaining, post-exploitation | [Open write-up](VulnNet-Endgame/README.md) |
| RootMe | Web exploitation, file uploads, reverse shells, SUID | [Open write-up](RootMe/README.md) |

## Tools & Skills Practised

- **Reconnaissance and enumeration:** Nmap, Gobuster, Enum4linux, SMBclient
- **Credential and hash auditing:** Hydra, John the Ripper, Hashcat
- **Web security:** Directory discovery, authentication testing, file-upload security
- **Linux security:** Filesystem and permission enumeration, SUID, `sudo`, privilege escalation
- **Windows security:** SMB enumeration, Active Directory reconnaissance, Kerberos attack concepts
- **Post-exploitation:** Shell access, account and permission analysis, attack-path documentation

## What Each Write-up Contains

Each room folder is maintained as an independent write-up and includes:
- Room overview and learning objectives
- Methodology and high-level attack workflow
- Tools and concepts used
- Key takeaways and skills practised
- Defensive lessons and remediation ideas
- Space for personal screenshots, evidence, and notes

## How to Use This Repository

Open a room folder and read its `README.md` for the room-specific notes. Add screenshots and your own command output where appropriate, while redacting passwords, private keys, tokens, and other sensitive information.

## Learning Goal

The aim of this repository is to build a structured record of practical cybersecurity skills, improve my penetration-testing methodology, and understand how vulnerabilities can be identified, validated, and prevented.

## Disclaimer

All activities documented here are performed in authorised learning environments such as TryHackMe. The content is intended for education and defensive security awareness. Do not use these techniques on systems without explicit permission.
