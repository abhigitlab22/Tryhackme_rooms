# Bounty Hacker — TryHackMe Write-up

**Focus:** FTP enumeration, credential auditing, SSH access, and Linux privilege escalation  
**Difficulty:** Not specified  
**Platform:** TryHackMe

## Overview

Bounty Hacker reinforces the importance of service enumeration and careful handling of exposed files. The room follows a common assessment pattern: identify an accessible service, inspect its contents, use the information gathered to test authentication in the lab, and assess the permissions available after gaining a foothold.

## Methodology and Room Summary

1. **Network reconnaissance** — Identified the target's exposed services and selected FTP and SSH for closer examination.
2. **FTP enumeration** — Investigated the FTP service and found accessible files containing task-related and password-related information.
3. **Credential assessment** — Reviewed the recovered lists and used them in a controlled authentication test against the room's SSH service.
4. **Initial access** — Established a user-level session using the credentials discovered during the exercise.
5. **Privilege escalation** — Enumerated local permissions and identified a `tar`-related privilege-escalation opportunity.

## Tools and Concepts

- Nmap — service discovery
- FTP client — file retrieval and service inspection
- Hydra — controlled SSH password-auditing exercise
- SSH — remote login
- Linux privilege enumeration — checking permissions and executable capabilities
- GTFOBins — understanding security implications of permitted binaries

## Key Takeaways

- An exposed file-transfer service may disclose information that makes other services easier to compromise.
- Password lists and operational notes should never be stored in locations accessible to unauthorised users.
- Credential testing should be scoped, rate-limited, and performed only with permission.
- A binary that appears harmless can become dangerous when it is granted excessive privileges or invoked in an unsafe context.
- Privilege escalation often depends on connecting information from local enumeration with the permissions actually assigned to the current account.

## Defensive Lessons

- Disable unnecessary FTP access and restrict file permissions and directory visibility.
- Avoid storing passwords in plaintext or in shared operational files.
- Use strong authentication, rate limiting, and monitoring for repeated SSH failures.
- Review privileged binaries and `sudo` rules against least-privilege requirements.
- Keep a record of changes to privileged files and investigate unexpected execution.

## Evidence and Notes

Document your scan results, the exposed files, the authentication finding, and the relevant permission configuration. Keep secrets and flags out of public screenshots where appropriate.

## Disclaimer

All testing described here is intended for the authorised TryHackMe environment only.
