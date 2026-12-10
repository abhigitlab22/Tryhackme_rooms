# Brooklyn Nine-Nine — TryHackMe Write-up

**Focus:** Service enumeration, anonymous FTP, steganography, and Linux privilege escalation  
**Difficulty:** Not specified  
**Platform:** TryHackMe

## Overview

Brooklyn Nine-Nine introduces a practical sequence of Linux enumeration tasks. The room highlights how seemingly minor exposures—such as an anonymously accessible file-transfer service, information concealed in files, or permissive administrative commands—can combine to compromise a system.

## Methodology and Room Summary

1. **Service enumeration** — Scanned the target and identified the services available for further investigation.
2. **FTP investigation** — Checked whether the FTP service permitted anonymous access and reviewed the files exposed through that access.
3. **Credential discovery** — Examined the recovered material for clues and used steganography techniques to inspect files for concealed information.
4. **User access** — Used the discovered credentials and other enumeration results to obtain an initial foothold.
5. **Privilege escalation** — Inspected permitted `sudo` commands and identified an unsafe configuration that could be used to obtain elevated privileges.

## Tools and Concepts

- Nmap — port and service enumeration
- FTP client — reviewing accessible FTP content
- Steganography utilities — inspecting files for hidden data
- Linux terminal — filesystem and account enumeration
- `sudo` — privilege and permission analysis

## Key Takeaways

- Anonymous FTP access can expose files that should not be publicly available.
- Files should be treated as potential sources of information, not just as ordinary documents; metadata and concealed content may matter during an investigation.
- Credentials found in one location should be handled carefully and not assumed to be safe for reuse elsewhere.
- Reviewing `sudo` permissions can reveal dangerous trust relationships between ordinary users and privileged programs.
- Good enumeration is systematic: record each service, finding, and lead before moving to the next stage.

## Defensive Lessons

- Disable anonymous FTP unless there is a documented business need; otherwise restrict it to read-only, non-sensitive content.
- Remove secrets from publicly accessible files and rotate any credentials that may have been exposed.
- Validate uploaded and shared files, and apply least-privilege access controls.
- Audit `sudoers` entries and monitor unexpected use of privileged commands.

## Evidence and Notes

Add screenshots, relevant commands, the files examined, and your own explanation of the privilege-escalation finding. Never publish recovered passwords or private data.

## Disclaimer

This write-up is based on an authorised TryHackMe lab. Do not test these techniques against systems without explicit permission.
