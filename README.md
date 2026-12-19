
# Linux Server Security: Incident Investigation & Hardening

## Project Overview

This project demonstrates foundational Linux system administration, defensive security, log analysis, incident investigation, and server hardening using an Ubuntu environment.

The exercise involved investigating a supplied SSH authentication log from a compromised Linux server, identifying evidence of unauthorized access, and implementing security controls on a separate Ubuntu machine to reduce the risk of similar attacks.

## Objectives

- Establish a baseline of the Ubuntu environment.
- Understand Linux users, groups, permissions, and access controls.
- Identify and install outstanding system updates.
- Investigate SSH authentication logs for suspicious activity.
- Identify failed authentication attempts and evidence of successful access.
- Harden SSH authentication settings.
- Configure a default-deny firewall policy.
- Produce an incident report documenting findings and remediation.

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Ubuntu Linux | Operating system and lab environment |
| Bash | Command-line administration |
| grep | Log filtering and investigation |
| awk | Extracting structured log fields |
| sort / uniq | Aggregating authentication activity |
| Regular expressions | Extracting relevant log data |
| OpenSSH | Remote access configuration and hardening |
| UFW | Host-based firewall |
| APT | Package updates and patch management |
| systemctl | Service management |

## Investigation Findings

The supplied authentication log contained:

- 126 total log entries.
- 115 failed password authentication attempts.
- Evidence of successful SSH authentication.
- Evidence of subsequent privileged activity.

The investigation used command-line filtering and text-processing pipelines to isolate suspicious authentication events and identify evidence of unauthorized access.

**Important:** The IP address in the supplied dataset is documentation-reserved. It is not evidence of an identifiable public attacker.

## Security Remediation

The Ubuntu lab environment was hardened through the following changes:

### SSH Hardening
- Disabled remote root login.
- Disabled password-based SSH authentication.
- Enabled public-key authentication.
- Validated SSH configuration before restarting the service.
- Tested that password authentication was refused.

### Firewall Configuration
- Configured UFW to deny inbound connections by default.
- Allowed outbound connections.
- Permitted inbound TCP port 22 for SSH.
- Enabled the firewall and verified its status.

### Patch Management
- Identified available package updates.
- Installed outstanding updates.
- Verified the remaining upgradeable package count.

## Validation

The following checks were used to validate the changes:

- `sudo sshd -t` — checked SSH configuration syntax.
- `sudo systemctl status ssh --no-pager` — checked SSH service status.
- `ssh alice@localhost` — tested that password-based authentication was rejected.
- `sudo ufw status verbose` — verified firewall policy and allowed rules.
- `apt list --upgradable` — checked outstanding updates.

## Skills Demonstrated

- Linux system administration
- Authentication and access control
- SSH security configuration
- Linux firewall administration
- Security log analysis
- Incident investigation
- Privilege and permission management
- Patch management
- Technical documentation
- Security remediation and validation

## Lessons Learned

This project reinforced the importance of understanding normal system behavior before investigating suspicious activity.

It also demonstrated that identifying suspicious activity is only one part of incident response. Investigators must establish what happened, determine potential impact, implement corrective controls, validate those controls, and communicate their findings.

## Future Improvements

- Automate authentication log analysis using Python.
- Implement centralized logging with Wazuh.
- Forward Linux authentication events into a SIEM.
- Create alerts for repeated failed authentication attempts.
- Develop automated Linux security configuration checks.
- Expand testing to include additional host-hardening controls.

---

**Environment:** Ubuntu Linux  
**Project Type:** Defensive Cybersecurity / Linux Security  
**Focus:** Incident Investigation, Log Analysis, Server Hardening

---

## Project Documentation and Evidence

Explore the supporting project materials:

- [Final Incident Report](incident-report/final-incident-report.md)
- [Original Incident Report](incident-report/incident-report.txt)
- [Investigation Commands](commands/investigation-commands.md)
- [Authentication Log Findings](evidence/02-log-analysis.txt)
- [SSH and Firewall Review](evidence/03-ssh-firewall-review.txt)
- [System Reconnaissance Screenshot](evidence/01-system-recon.png)
- [Lessons Learned and Future Improvements](docs/lessons-learned.md)

## Project Limitations

This project uses a supplied authentication log dataset.
The investigation environment and the Ubuntu hardening
environment are separate. The findings do not establish
that the Ubuntu virtual machine was compromised.
