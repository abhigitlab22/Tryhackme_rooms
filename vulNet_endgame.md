# VulnNet: Endgame — TryHackMe Write-up

**Focus:** Multi-stage web exploitation, enumeration, vulnerability chaining, and post-exploitation analysis  
**Difficulty:** Not specified  
**Platform:** TryHackMe

## Overview

VulnNet: Endgame is a multi-stage assessment that emphasises persistence in the investigative process. Rather than relying on one isolated weakness, the room requires findings from different stages to be connected. It provides practice in web reconnaissance, identifying application weaknesses, validating leads, and continuing enumeration after initial access.

## Methodology and Room Summary

1. **Initial reconnaissance** — Mapped the target's exposed services and identified the web-facing components that warranted further review.
2. **Web enumeration** — Investigated accessible pages, directories, application behaviour, and other exposed information for useful leads.
3. **Vulnerability analysis** — Evaluated the findings and considered how weaknesses could interact. The key lesson was to validate each observation rather than assume that an unusual response is automatically exploitable.
4. **Vulnerability chaining** — Combined the relevant findings into a multi-stage path through the lab.
5. **Post-exploitation enumeration** — After obtaining access, reviewed the environment, permissions, and available information to understand the remaining path to the room's objectives.

## Tools and Concepts

- Nmap — network and service enumeration
- Gobuster — web directory and content discovery
- Browser developer tools and HTTP inspection — application behaviour analysis
- Linux/Windows command-line utilities — post-access enumeration, depending on the target stage
- Vulnerability chaining — connecting multiple weaknesses into one attack path

## Key Takeaways

- A thorough assessment starts with a broad view of the attack surface and narrows down based on evidence.
- Web enumeration should include application behaviour and configuration clues, not only directory names.
- Several individually limited weaknesses can become serious when chained together.
- Initial access is not the end of an assessment; post-exploitation enumeration helps establish the actual impact and identify the next security boundary.
- Reproducible notes make complex, multi-stage investigations easier to understand and verify.

## Defensive Lessons

- Maintain an inventory of exposed services and remove unnecessary endpoints.
- Keep web frameworks, plugins, and server software patched.
- Validate inputs, enforce secure access controls, and avoid exposing sensitive configuration or backup files.
- Segment services and restrict lateral movement between components.
- Log and investigate suspicious web requests, process execution, and privilege changes.

## Evidence and Notes

Because this room involves multiple stages, add a timeline of discoveries, screenshots of important evidence, and a concise explanation of how each finding led to the next. Include only lab-safe information.

## Disclaimer

This write-up documents learning in the authorised TryHackMe environment. All techniques must remain within explicitly authorised systems.
