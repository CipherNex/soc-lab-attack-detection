# SOC Lab: Attack Simulation & Detection

Built an isolated virtual lab with an attacker (Kali Linux) and target
(Ubuntu Server) machine to simulate an SSH brute-force attack, then
detected it through log analysis.

## Lab Setup
- Attacker: Kali Linux (192.168.64.2)
- Target: Ubuntu Server with OpenSSH (192.168.64.3)
- Both VMs run in UTM on an isolated host-only network

## Attack
1. Reconnaissance: Nmap scan identified port 22/tcp open, running
   OpenSSH 10.2p1 on Ubuntu.
2. Brute-force: Hydra ran a password list against the SSH service and
   found the valid credential (labuser / Password123) in seconds.

## Detection
Reviewed /var/log/auth.log on the target and found the failed-then-
accepted login pattern: several failed logins from the same IP in
quick succession, followed by a success — a clear brute-force signature.

## Response / Recommendations
- Enforce a strong password policy or move to SSH key authentication.
- Install fail2ban to automatically block IPs after repeated failures.
- Disable password authentication over SSH where possible.
- Monitor auth.log or forward it to a SIEM for real-time alerting.

## Evidence
- 12-nmap-scan.png: reconnaissance
- 13-hydra-attack.png: the attack and successful credential
- 14-ssh-access.png: confirmed access with the found credential
- 15-auth-log.png: detection evidence from auth.log
- incident-report.md: full written incident report

## Skills Demonstrated
Reconnaissance (Nmap), attack simulation (Hydra), log analysis,
incident detection, and security hardening recommendations.
