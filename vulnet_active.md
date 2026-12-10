# VulnNet: Active — TryHackMe Write-up

**Focus:** Windows enumeration, SMB, Active Directory, Kerberoasting, and AS-REP roasting  
**Difficulty:** Not specified  
**Platform:** TryHackMe

## Overview

VulnNet: Active focuses on assessing a Windows domain environment. It provides practice in discovering domain information, examining SMB exposure, identifying accounts and authentication weaknesses, and understanding how service-account configuration can affect Active Directory security.

## Methodology and Room Summary

1. **Host and service discovery** — Identified the target's exposed Windows services and prioritised domain-related services for investigation.
2. **SMB enumeration** — Reviewed accessible SMB shares and gathered information available through the file-sharing service.
3. **Domain reconnaissance** — Enumerated domain-related information and user accounts to build an understanding of the Active Directory environment.
4. **Authentication assessment** — Investigated Kerberoasting and AS-REP roasting concepts in the context of the lab, focusing on accounts whose configuration could expose password-derived material.
5. **Privilege-path analysis** — Used the collected information to understand the available route through the domain and the permissions associated with relevant accounts.

## Tools and Concepts

- Nmap — Windows service discovery
- SMBclient — SMB share interaction
- Enum4linux — SMB and Windows information gathering
- Impacket toolkit — Active Directory protocol and authentication assessment
- Kerberoasting — assessing service-account password exposure
- AS-REP roasting — assessing accounts that do not require Kerberos pre-authentication
- Active Directory — users, groups, services, and permissions

## Key Takeaways

- SMB shares can expose useful domain information and should be reviewed for excessive access.
- Active Directory enumeration is about relationships as much as individual accounts: users, groups, service accounts, and permissions form a connected environment.
- Service accounts are attractive targets when they use weak passwords or have excessive privileges.
- Kerberoasting and AS-REP roasting demonstrate how particular Kerberos configurations can create offline password-auditing risks.
- Privilege escalation in a domain environment should be understood as a chain of permissions and trust relationships, not simply a single exploit.

## Defensive Lessons

- Restrict SMB shares and remove unnecessary anonymous or broad access.
- Use long, unique, managed passwords for service accounts and rotate them appropriately.
- Prefer Group Managed Service Accounts where suitable.
- Require Kerberos pre-authentication wherever possible and audit accounts configured without it.
- Apply least privilege to domain users and service accounts; monitor unusual ticket requests and authentication activity.

## Evidence and Notes

Add the domain enumeration notes, share-access findings, account configuration observations, and a diagram of the privilege path you identified. Redact hashes, credentials, and sensitive domain details.

## Disclaimer

This write-up covers techniques practised in an authorised TryHackMe Active Directory lab. Do not use them against real domains without written authorisation.
