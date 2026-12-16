# Cybersecurity Penetration Testing Home Lab

## Project Overview

Designed and implemented an isolated cybersecurity laboratory using Kali Linux, Metasploitable 2, and Oracle VirtualBox to conduct network reconnaissance, vulnerability assessment, controlled security validation, and network traffic analysis.

## Project Objectives

- Deploy a secure, isolated virtual testing environment.
- Identify exposed network services and potential vulnerabilities.
- Validate security misconfigurations.
- Analyze network traffic and unencrypted communications.
- Document security findings and recommend remediation strategies.

## Technologies and Tools

- Kali Linux
- Metasploitable 2
- Oracle VirtualBox
- Nmap
- Nmap Scripting Engine (NSE)
- Wireshark
- TShark
- NetworkManager
- Linux Command Line

## Network Architecture

| Machine | IP Address | Role |
|---|---|---|
| Kali Linux | 192.168.100.10 | Security testing workstation |
| Metasploitable 2 | 192.168.100.20 | Vulnerable target |

Internal Network: PentestLab

Subnet: 192.168.100.0/24

[View Network Architecture](network-diagram/architecture.md)

## Assessment Results

- 23 open TCP ports discovered.
- 977 closed TCP ports identified.
- Two confirmed security weaknesses.
- One potential critical vulnerability.
- Successful network connectivity with 0% packet loss.
- Successful ICMP, TCP, and HTTP packet analysis.

## Security Findings

| Finding | Severity | Status |
|---|---|---|
| CVE-2011-2523: Potential vsftpd backdoor | Critical | Unconfirmed |
| Anonymous FTP access | Medium | Confirmed |
| Unencrypted HTTP traffic | Medium | Confirmed |

## Troubleshooting Experience

During the project, I diagnosed and resolved several technical challenges:

- Missing IPv4 addresses and routing tables.
- NetworkManager configuration issues.
- Nmap DNS resolution errors.
- TShark file permission errors.
- Wireshark packet capture and evidence preservation issues.

## Skills Demonstrated

- Network security and segmentation
- Linux system administration
- TCP/IP networking
- Network reconnaissance
- Vulnerability assessment
- CVE and CVSS research
- Packet capture and protocol analysis
- Technical troubleshooting
- Security documentation
- Remediation planning

## Project Documentation

- [Penetration Testing Report](reports/penetration-testing-report.md)
- [Network Architecture](network-diagram/architecture.md)
- [Initial Nmap Scan](nmap-results/initial-scan.txt)
- [Service Version Scan](nmap-results/service-scan.txt)
- [Vulnerability Findings](vulnerability-assessment/findings.txt)

## Ethical Disclaimer

All security testing was conducted against an intentionally vulnerable virtual machine within a privately owned, isolated laboratory. No external or unauthorized systems were targeted.

## Conclusion

This project strengthened my practical understanding of offensive and defensive cybersecurity principles, including identifying security exposures, validating misconfigurations, analyzing network communications, and developing remediation recommendations.
