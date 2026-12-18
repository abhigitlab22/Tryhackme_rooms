
# Cheese CTF — TryHackMe Write-up

**Focus:** SQL Injection | Local File Inclusion (LFI) | PHP Filter Chains | Remote Code Execution | SSH | Linux Privilege Escalation  
**Difficulty:** Easy  
**Category:** Web Exploitation | Linux | Privilege Escalation  
**Platform:** TryHackMe

## Overview

Cheese CTF is a beginner-friendly but technically valuable room that demonstrates how web application vulnerabilities and Linux misconfigurations can be chained to compromise a target system.

The challenge begins with a web application authentication weakness. Further investigation reveals a Local File Inclusion (LFI) vulnerability, which can be leveraged through PHP filter chains to achieve Remote Code Execution (RCE).

After obtaining an initial shell, the assessment moves to Linux privilege enumeration, SSH key permissions, systemd timer configuration, and an improperly secured SUID binary.

The room highlights the importance of investigating both the application layer and the underlying operating system during a penetration test.

## Methodology and Room Summary

### 1. Initial Reconnaissance

Started by identifying the target machine and investigating its exposed services.

Used Nmap to examine the target's network surface. The room uses port spoofing, so a broad scan may report many apparent open ports that do not correspond to genuine services. Follow-up checks help distinguish real services from misleading responses.

The web application running over HTTP was selected for further investigation.

**Tool:** Nmap

### 2. Web Application Enumeration

Visited the web application and explored the available pages, including its login functionality.

Inspected the application's behaviour and identified parameters and endpoints that could be investigated further. Directory and file discovery helped reveal additional web resources.

**Tools:** Browser Developer Tools, Gobuster / FFUF / Feroxbuster

### 3. SQL Injection — Authentication Bypass

Investigated the login form and identified an SQL injection weakness.

The application did not safely handle user-supplied input in its database query. This allowed the authentication logic to be manipulated in the authorised lab environment.

**Concepts practised:**
- Understanding how SQL queries process user input.
- Recognising unsafe query construction.
- Identifying authentication-bypass risks.
- Understanding why parameterised queries are important.

**Tool:** Burp Suite or browser-based request inspection

### 4. Local File Inclusion (LFI)

After gaining access to the relevant application functionality, examined a file-related parameter in the web application.

The parameter accepted user-controlled input that was used to include a file. This behaviour indicated a Local File Inclusion vulnerability.

LFI can expose sensitive server-side files and, depending on the application and environment, may provide a route to further compromise.

**Concepts practised:**
- Understanding file inclusion vulnerabilities.
- Identifying unsafe handling of file paths.
- Recognising the risk of exposing application source code and configuration files.

### 5. PHP Filter Chain — LFI to RCE

Investigated PHP stream filters as a way to interact with the vulnerable file inclusion functionality.

PHP filter chains can transform data during file operations. In this room, the technique is used to turn the LFI weakness into Remote Code Execution, eventually providing command execution in the context of the web server account.

This established the initial foothold on the target as the `www-data` user.

**Tools and concepts:**
- PHP stream filters
- PHP filter-chain generation utilities
- Curl / HTTP request inspection
- Netcat
- Reverse shells
- Remote Code Execution

### 6. Privilege Escalation — www-data to comte

After obtaining the initial shell, performed Linux filesystem and permission enumeration.

Investigated user directories and SSH configuration files. Found that the `authorized_keys` file associated with the `comte` account had unsafe write permissions.

Because the file could be modified, an SSH public key could be added in the lab, allowing authentication as the `comte` user.

This demonstrated how incorrect file permissions can undermine SSH authentication security.

**Concepts practised:**
- Linux file permissions
- SSH public/private key authentication
- Writable configuration files
- Local account and permission enumeration

### 7. Privilege Escalation — comte to root

After accessing the `comte` account, inspected the user's permitted administrative commands.

The room provides a systemd-related privilege-escalation path involving an `exploit.timer` configuration and an associated service.

The timer configuration contained an issue that prevented the service from running correctly. The writable timer configuration and the user's permitted systemctl operations allowed the configuration to be corrected and the service to be triggered.

The service copied the `xxd` binary into `/opt` and assigned it SUID permissions.

Because the resulting binary ran with elevated privileges, its functionality could be abused to access files that the ordinary user should not be able to access, completing the root-level objective.

**Tools and concepts:**
- `sudo -l` — reviewing permitted administrative commands
- `systemctl` — managing systemd services and timers
- Systemd timer and service configuration
- SUID permissions
- GTFOBins — understanding the security implications of privileged binaries
- Linux privilege escalation

## Tools and Technologies Used

- **Nmap:** Network scanning and service enumeration.
- **Gobuster / FFUF / Feroxbuster:** Web directory and file discovery.
- **Burp Suite:** Inspecting and modifying HTTP requests.
- **Curl:** Sending HTTP requests and examining application responses.
- **PHP Filter Chain Generator:** Understanding and testing PHP filter-chain techniques in the lab.
- **Netcat:** Receiving and interacting with a reverse-shell connection.
- **SSH:** Remote access using key-based authentication.
- **Linux Terminal:** Filesystem, account, and permission enumeration.
- **systemctl:** Inspecting and managing systemd services and timers.
- **GTFOBins:** Learning how Unix binaries can be abused when assigned excessive privileges.
- **Kali Linux / TryHackMe AttackBox:** Penetration-testing environment.

## Key Takeaways

- **SQL Injection:** Learned how unsafe handling of user input in database queries can allow authentication bypass and other database-related attacks.
- **Input Validation:** Understood why filtering a few suspicious characters is not a reliable defence against SQL injection.
- **Local File Inclusion:** Gained practical understanding of how user-controlled file paths can expose sensitive files on a server.
- **PHP Filter Chains:** Learned that PHP stream filters can be combined in unexpected ways and that insecure file inclusion can become more serious than simple file disclosure.
- **Remote Code Execution:** Understood how a web application vulnerability can lead to command execution under the privileges of the web server account.
- **Linux File Permissions:** Learned how incorrectly configured permissions on sensitive files can allow one user to influence another user's access.
- **SSH Key Security:** Understood the importance of protecting `authorized_keys` files and ensuring that only the intended account owner or administrator can modify them.
- **Systemd Security:** Gained experience examining systemd timer and service configurations and understanding the risks of allowing untrusted users to modify privileged service definitions.
- **SUID Privilege Escalation:** Learned how SUID binaries execute with the file owner's effective privileges and why unnecessary SUID permissions can create serious security risks.
- **Attack Chaining:** Understood how multiple weaknesses across a web application and Linux system can be combined to achieve complete system compromise.

## Defensive Lessons

- Use parameterised SQL queries and prepared statements to prevent SQL injection.
- Apply strict allowlists to file inclusion functionality instead of accepting arbitrary user-controlled paths.
- Review PHP stream-wrapper usage and application file-handling behaviour.
- Run web applications with dedicated, minimally privileged service accounts.
- Restrict write permissions on SSH directories and `authorized_keys` files.
- Keep SSH strict permission checking enabled and protect private keys.
- Restrict access to systemd service and timer configuration files.
- Audit `sudoers` rules and avoid granting unnecessary systemctl permissions.
- Regularly review SUID-enabled binaries and remove unnecessary special permissions.
- Monitor suspicious web requests, unexpected process execution, changes to privileged files, and unusual authentication activity.

## Skills Practised

- Network reconnaissance and service enumeration.
- Web application enumeration.
- SQL injection analysis.
- Local File Inclusion (LFI).
- PHP filter-chain concepts.
- Remote Code Execution (RCE).
- Reverse-shell fundamentals.
- Linux filesystem and permission enumeration.
- SSH key authentication and security.
- Systemd timer and service analysis.
- SUID-based privilege-escalation analysis.
- Vulnerability chaining and penetration-testing methodology.

## Evidence and Notes
<img width="625" height="925" alt="Screenshot from 2026-12-18 11-24-19" src="https://github.com/user-attachments/assets/2725b12d-c12d-4490-8aca-b354a6d67aac" />
<img width="1514" height="682" alt="Screenshot from 2026-12-18 11-41-07" src="https://github.com/user-attachments/assets/6888a3c8-6dc5-4cc7-a797-a85c680bdf7c" />




## Disclaimer

This write-up documents techniques practised in the authorised TryHackMe Cheese CTF environment. The information is intended for educational purposes and defensive security awareness. Only test these techniques on systems you own or have explicit permission to assess.
