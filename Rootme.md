# RootMe — TryHackMe Write-up

**Focus:** Web exploitation, file-upload security, reverse shells, Linux enumeration, and SUID privilege escalation  
**Difficulty:** Easy  
**Category:** Web Exploitation | Linux | Privilege Escalation  
**Platform:** TryHackMe

## Overview

RootMe is an introductory penetration-testing room that demonstrates how a web application weakness can provide an initial foothold on a Linux host. The exercise then moves from web enumeration to remote shell access and local privilege analysis. It is a useful introduction to the relationship between application security and operating-system permissions.

## Methodology and Room Summary

1. **Network reconnaissance** — Used Nmap to identify the target's exposed ports and services, establishing which parts of the system were available for further investigation.
2. **Web directory enumeration** — Used Gobuster to discover directories and paths that were not immediately visible through normal browsing.
3. **File-upload analysis** — Investigated the application's upload functionality and considered how insufficient file validation could allow an uploaded file to be executed or interpreted in an unsafe way.
4. **Initial access** — Used the lab's file-upload weakness to establish a reverse-shell connection, gaining a foothold on the target.
5. **Linux enumeration** — Inspected the filesystem, user context, and permission configuration to identify possible privilege-escalation paths.
6. **SUID analysis** — Reviewed SUID-enabled executables and used GTFOBins as a reference to understand how an incorrectly configured binary could provide elevated execution.
7. **Privilege escalation** — Validated the identified permission weakness within the room and completed the escalation objective.

## Tools and Concepts

- **Nmap:** Network scanning and service enumeration.
- **Gobuster:** Web directory and content discovery.
- **Netcat:** Receiving and interacting with a reverse-shell connection in the lab.
- **Linux terminal:** User, filesystem, process, and permission enumeration.
- **GTFOBins:** Reference for understanding the security implications of Unix binaries and their permission contexts.
- **Kali Linux / TryHackMe AttackBox:** Lab environment used to conduct the assessment.

## Key Takeaways

- **Reconnaissance provides direction.** Identifying open ports and services helps prioritise the next stages of an assessment.
- **Hidden paths matter.** Directory enumeration can uncover application functionality or resources that are not linked from the main page.
- **File uploads need strict validation.** Checking only a filename or browser-provided content type is insufficient. Applications should validate file content, restrict allowed formats, rename uploads, store them outside executable web paths, and apply safe permissions.
- **A reverse shell is a foothold, not full control.** Initial access provides a user context; further enumeration is needed to understand what that account can access.
- **Linux permissions can determine system security.** SUID programs execute with the file owner's effective privileges, so unexpected SUID binaries deserve careful investigation.
- **GTFOBins is a useful learning reference.** It helps explain why certain binaries can be dangerous in privileged contexts; the binary's actual permissions and execution environment must always be checked.
- **Privilege escalation is often a configuration problem.** Secure defaults, least privilege, and regular permission audits reduce the risk of a low-privileged account gaining administrative control.

## Defensive Lessons

- Validate uploaded files using content inspection, allowlists, size limits, and safe storage locations.
- Prevent uploaded content from being executed by the web server.
- Run web applications with dedicated, low-privilege service accounts.
- Audit SUID/SGID binaries and remove unnecessary special permissions.
- Monitor unexpected child processes, outbound connections, and changes to privileged files.
- Keep operating-system packages and web components updated.

## Evidence and Notes

Add your own Nmap and Gobuster findings, screenshots of the upload behaviour, a short explanation of the shell connection, and the SUID permission finding. Do not include reusable payloads, credentials, or sensitive information from outside the lab.

## Disclaimer

This write-up documents techniques practised in the authorised TryHackMe RootMe room. Only test file-upload handling, shell access, and privilege boundaries on systems you own or are explicitly authorised to assess.
