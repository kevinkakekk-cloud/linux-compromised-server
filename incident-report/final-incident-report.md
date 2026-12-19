# Linux Security Investigation and Hardening Report

## 1. Executive Summary

This project involved investigating a supplied Linux SSH authentication
log dataset and reviewing the security configuration of a separate
Ubuntu virtual machine.

The investigation identified repeated failed authentication attempts,
successful public-key authentication events, and privileged sudo activity.

The Ubuntu environment was reviewed to assess SSH security settings
and host firewall configuration.

## 2. Investigation Scope

- Platform: Ubuntu Linux
- Log source: Supplied authentication log dataset
- Log file: auth.log
- Investigation tools: grep, sort, uniq, regular expressions
- Security controls reviewed: OpenSSH and UFW

The supplied log dataset and Ubuntu hardening environment are separate.
The investigation does not establish that the Ubuntu VM was compromised.

## 3. Authentication Findings

A total of 115 failed password attempts were identified.

### Failed attempts by source IP

| Source IP | Failed attempts |
|---|---:|
| 203.0.113.47 | 102 |
| 192.0.2.146 | 9 |
| 10.0.0.9 | 4 |

The first address accounted for approximately 88.7% of failed attempts.

The addresses 203.0.113.47 and 192.0.2.146 are reserved
documentation addresses. 10.0.0.9 is a private IPv4 address.

### Successful authentication

The dataset contained successful public-key authentication events
for accounts including Alice and Bob.

### Privileged activity

A sudo event showed the admin account executing:

`/usr/bin/cat /etc/shadow`

as root.

Access to /etc/shadow is sensitive and warrants investigation.
The available log evidence alone does not establish whether the
activity was malicious or authorized.

## 4. SSH Security Review

The effective SSH configuration showed:

- PermitRootLogin: no
- PasswordAuthentication: no
- PubkeyAuthentication: yes

The SSH configuration validation completed successfully using:

`sudo sshd -t`

The SSH service was active.

## 5. Firewall Review

UFW was active with:

- Default incoming policy: deny
- Default outgoing policy: allow
- SSH TCP port 22: allowed from anywhere
- IPv4 and IPv6 SSH rules present

Allowing SSH from any source is a potential exposure.
A production deployment should consider restricting SSH to trusted
management addresses or using a VPN or bastion host.

## 6. Recommendations

1. Review successful authentication events for account legitimacy.
2. Investigate privileged access to /etc/shadow.
3. Restrict SSH access to trusted management networks where practical.
4. Continue using SSH public-key authentication.
5. Keep remote root login disabled.
6. Maintain regular security updates.
7. Forward authentication logs to a centralized SIEM.
8. Configure alerts for repeated failed logins and unusual privileged activity.

## 7. Limitations

This investigation used a supplied log dataset.
It does not independently establish the identity of an attacker,
the success of an unauthorized compromise, or the intent behind
the privileged activity.

The Ubuntu VM security review demonstrates configuration
assessment and validation, not proof that the VM experienced
the events in the supplied log.

## 8. Conclusion

This project demonstrated Linux authentication log analysis,
identification of suspicious activity, SSH security assessment,
firewall review, and security documentation.

It reinforced the importance of correlating authentication events,
privileged activity, and host security controls before reaching
incident conclusions.
