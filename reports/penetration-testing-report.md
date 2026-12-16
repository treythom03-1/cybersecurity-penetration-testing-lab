# Penetration Testing and Vulnerability Assessment

## 1. Executive Summary

This project demonstrates a controlled penetration testing and vulnerability assessment conducted within an isolated virtual laboratory. The objective was to identify exposed network services, evaluate security weaknesses, validate security misconfigurations, and recommend appropriate remediation strategies.

The assessment identified 23 open TCP ports, two confirmed security weaknesses, and one potential critical vulnerability.

## 2. Lab Environment

- Host Operating System: Windows 11
- Virtualization Platform: Oracle VirtualBox
- Testing Machine: Kali Linux
- Target Machine: Metasploitable 2
- Testing IP: 192.168.100.10
- Target IP: 192.168.100.20
- Internal Network: PentestLab
- Subnet: 192.168.100.0/24

All testing was restricted to an authorized, isolated laboratory environment.

## 3. Tools Utilized

- Nmap: Network reconnaissance and service identification
- Nmap NSE: Security configuration validation
- Wireshark: Network traffic and protocol analysis
- TShark: Command-line packet capture
- NetworkManager: IP configuration and troubleshooting
- Linux CLI: System administration and evidence collection

## 4. Assessment Methodology

1. Deploy and configure virtual machines.
2. Establish an isolated internal network.
3. Configure static IP addresses.
4. Troubleshoot and verify network connectivity.
5. Perform network reconnaissance and service detection.
6. Research potential vulnerabilities.
7. Validate anonymous FTP access.
8. Capture and analyze ICMP, TCP, and HTTP traffic.
9. Document findings and remediation recommendations.

## 5. Security Findings

### Finding 001: Potential vsftpd Backdoor

- Port: 21/TCP
- Software: vsftpd 2.3.4
- CVE: CVE-2011-2523
- CVSS v3.1: 9.8
- Severity: Critical
- Status: Potential; not confirmed

The detected software version corresponds to a known compromised distribution. Further validation would be required to establish whether the installed build contains the backdoor.

Remediation: Replace the affected software with a trusted, supported version.

### Finding 002: Anonymous FTP Access

- Port: 21/TCP
- Severity: Medium (Preliminary)
- Status: Confirmed
- Evidence: FTP response code 230

Anonymous FTP authentication was successfully validated using the Nmap Scripting Engine.

Remediation: Disable anonymous FTP access and use authenticated, encrypted file transfer services.

### Finding 003: Unencrypted HTTP Traffic

- Port: 80/TCP
- Severity: Medium (Preliminary)
- Status: Confirmed

Wireshark revealed readable HTTP requests, responses, and webpage content, demonstrating the absence of transport encryption.

Remediation: Implement HTTPS using TLS and remove exposed credentials from webpage content.

## 6. Network Traffic Analysis

ICMP packet analysis confirmed successful communication between the virtual machines with zero packet loss.

TCP analysis demonstrated the three-way handshake and successful HTTP communication.

Packet captures were collected using Wireshark and TShark and preserved as technical evidence.

## 7. Conclusion

This assessment demonstrated practical skills in Linux administration, network security, vulnerability identification, protocol analysis, troubleshooting, and technical documentation.

The findings highlight the importance of network segmentation, secure configurations, software patching, encrypted communication, and continuous security monitoring.
