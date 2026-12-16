# Network Architecture

```mermaid
flowchart TD
    A[Windows 11 Host] --> B[Oracle VirtualBox]
    B --> C[Kali Linux]
    B --> D[Metasploitable 2]
    C --> E[PentestLab Internal Network]
    D --> E
    C --- F[192.168.100.10]
    D --- G[192.168.100.20]
    E --- H[Subnet: 192.168.100.0/24]
    E --- I[No External Network Access]
```

## Network Configuration

- Network Type: Internal Network
- Network Name: PentestLab
- Subnet Mask: 255.255.255.0
- Default Gateway: None
- Testing Machine: Kali Linux
- Target Machine: Metasploitable 2

All security testing was restricted to the isolated lab.
