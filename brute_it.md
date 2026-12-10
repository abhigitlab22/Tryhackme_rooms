# Brute It — TryHackMe Write-up

**Focus:** Web enumeration, password attacks, SSH key analysis, and Linux privilege escalation  
**Difficulty:** Not specified  
**Platform:** TryHackMe

## Overview

Brute It is a hands-on room covering several foundational stages of a penetration-testing workflow. The exercise combines web reconnaissance, credential discovery, password recovery, remote access, and Linux privilege escalation. It demonstrates how information exposed by a web application or poorly protected credentials can become a route into a host.

## Methodology and Room Summary

1. **Reconnaissance and enumeration** — Began by identifying exposed services and investigating the web application for accessible content and hidden directories.
2. **Web authentication testing** — Examined the login surface and practised a controlled brute-force workflow against the room's authentication mechanism using Hydra.
3. **SSH key analysis** — Obtained an SSH private key and investigated whether it was protected by a passphrase. Used John the Ripper to audit and recover the passphrase in the lab.
4. **Remote access** — Used the recovered credentials to access the target through SSH.
5. **Privilege escalation** — Reviewed the user's permitted `sudo` capabilities and identified a misconfiguration that allowed privileges to be elevated.

## Tools and Concepts

- Nmap — service discovery and port enumeration
- Gobuster — web content and directory discovery
- Hydra — password-auditing practice against the lab login service
- John the Ripper — private-key passphrase auditing
- SSH — secure remote access
- Linux `sudo` permissions — privilege-boundary analysis

## Key Takeaways

- Enumeration should come before exploitation; exposed services and web paths can reveal the next useful lead.
- Authentication controls should be assessed carefully, including rate limiting, lockout policies, and password strength.
- An SSH private key is only as secure as its storage and passphrase protection.
- `sudo` permissions should follow least privilege. Broad or unsafe command permissions can create privilege-escalation paths.
- A successful assessment documents both the weakness and the defensive correction.

## Defensive Lessons

- Restrict access to administrative interfaces and sensitive files.
- Enforce strong, unique passwords, MFA where possible, and rate limiting.
- Protect private keys with suitable permissions and passphrases; rotate exposed credentials.
- Audit `sudoers` rules and grant only the minimum commands required.
- Monitor authentication failures and unexpected privilege changes.

## Evidence and Notes

Add your own screenshots, commands, findings, and flag locations here. Redact passwords, private keys, tokens, and any information that could be reused outside the authorised lab.

## Disclaimer

This write-up describes learning activities performed in the authorised TryHackMe environment. Use these techniques only on systems for which you have explicit permission.
