# Simple CTF — TryHackMe Write-up

**Focus:** FTP Enumeration | Web Exploitation | Credential Discovery | Linux Privilege Escalation  
**Difficulty:** Easy  
**Category:** Network Security | Web Exploitation | Linux  
**Platform:** TryHackMe

## Overview

Simple CTF is a beginner-friendly penetration-testing room that introduces fundamental techniques used to identify and exploit common security vulnerabilities in a Linux-based target.

The room focuses on network reconnaissance, FTP enumeration, web application discovery, vulnerability identification, and Linux privilege escalation. It demonstrates how multiple security weaknesses can be combined to gain initial access and eventually obtain elevated privileges.

## Methodology and Room Summary

### 1. Network Reconnaissance
Performed network scanning using Nmap to identify open ports and discover the services running on the target machine.

Analysed the service versions and gathered information that helped determine potential areas for further investigation.

### 2. FTP Enumeration
Investigated the FTP service to identify possible misconfigurations and accessible resources.

Checked the service for anonymous access and examined the available information for useful clues.

### 3. Web Enumeration
Explored the web server and performed directory enumeration using Gobuster to discover hidden directories and application endpoints.

Identified additional web application information that helped guide the vulnerability assessment.

### 4. Vulnerability Identification
Investigated the discovered application and service versions for known security weaknesses.

Analysed the available vulnerability information and identified an exploitable weakness in the target environment.

### 5. Initial Access
Used the information obtained during enumeration to establish initial access to the target system.

Examined the available user-level access and continued investigating the Linux environment.

### 6. Linux Privilege Escalation
Performed local enumeration to identify possible privilege-escalation opportunities.

Reviewed user permissions and available privileged commands, identifying a misconfiguration that allowed access to elevated privileges.

## Tools and Technologies Used

- **Nmap:** Network scanning and service version detection.
- **Gobuster:** Web directory and content enumeration.
- **FTP:** File transfer service enumeration.
- **SearchSploit:** Searching for publicly documented vulnerabilities.
- **Linux Terminal:** System and permission enumeration.
- **GTFOBins:** Reference for understanding potentially dangerous Linux binaries and privilege configurations.
- **Kali Linux / TryHackMe AttackBox:** Penetration-testing environment.

## Key Takeaways

- **Network Enumeration:** Learned how to identify open ports, running services, and service versions using Nmap.
- **FTP Security:** Understood the risks associated with improperly configured FTP services and exposed files.
- **Web Directory Discovery:** Gained practical experience discovering hidden web directories using Gobuster.
- **Vulnerability Research:** Practised identifying potential vulnerabilities based on service and application information.
- **Initial Access:** Understood how information gathered during reconnaissance can contribute to obtaining a foothold.
- **Linux Privilege Escalation:** Improved understanding of Linux permissions and the security implications of misconfigured privileged commands.
- **Attack Surface Analysis:** Learned how multiple weaknesses across different services can contribute to compromising a system.

## Defensive Lessons

- Disable unnecessary services and restrict access to exposed network ports.
- Avoid anonymous FTP access unless absolutely necessary.
- Keep web applications and server software updated.
- Regularly audit web directories and remove sensitive or unnecessary files.
- Apply least-privilege principles to Linux users and privileged commands.
- Monitor authentication attempts and suspicious system activity.

## Skills Practised

- Network reconnaissance and service enumeration.
- FTP service investigation.
- Web directory brute-forcing.
- Vulnerability research and identification.
- Linux system enumeration.
- Privilege escalation analysis.
- Penetration-testing methodology.

## Disclaimer

This write-up documents learning activities performed in the authorised TryHackMe Simple CTF environment. All techniques are intended for educational purposes and should only be used on systems for which explicit permission has been granted.
