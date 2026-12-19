# Lessons Learned and Future Improvements

## Technical Lessons

### 1. Linux Authentication Monitoring
I learned how to analyze Linux authentication logs using grep,
regular expressions, sort, and uniq to identify failed login
attempts, source addresses, and successful authentication events.

### 2. SSH Security
I learned the importance of disabling remote root login,
disabling password-based authentication, and using SSH keys
for remote access.

### 3. Firewall Security
I reviewed UFW firewall policies and learned how default-deny
inbound rules reduce unnecessary network exposure.

### 4. Privileged Access Monitoring
I identified sudo activity involving access to /etc/shadow.
This reinforced the importance of investigating privileged
operations and validating whether they were authorized.

## What I Would Improve

If I expanded this project into a production-style environment,
I would:

- Forward Linux authentication logs to a centralized SIEM.
- Build detection rules for repeated failed authentication.
- Alert on unusual privileged access.
- Automate log parsing with Python.
- Restrict SSH access to trusted management networks.
- Implement automated security configuration checks.
- Establish a repeatable incident response workflow.

## Business and Security Impact

These practices improve visibility into authentication activity,
reduce unnecessary remote access exposure, and help security
teams identify potentially suspicious behavior earlier.

Centralized logging and automated detection would also reduce
manual investigation effort and improve incident response.
