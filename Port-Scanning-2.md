# Nmap Usage & Flags – Reference Page

This page collects Nmap flags, commands, and techniques used in Lab 2.1 and Lab 2.2 for scanning, service identification, OS detection, and RDP testing.

---

## Basic Host Discovery
```
sudo nmap 10.0.17.59
```

- Determines if host is up
- Default top 1000 TCP ports

---

## Port Scanning (Specific Ports)
```
sudo nmap -p 9999 10.0.17.59
sudo nmap -p 3389 10.0.17.59
```

- `-p <ports>` selects a specific port or comma-separated list

Examples used:
- `9999` filtered (before RDP enabled)
- `3389` open (after enabling RDP)

---

## Port Range Scanning
```
sudo nmap -p 1-6000 10.0.17.59
```

- Scans all ports from 1 to 6000
- Used to detect SMB and NetBIOS services

---

## Version Detection
```
sudo nmap -sV -p 3389 10.0.17.59
```

- `-sV` identifies service + version
- Shows `Microsoft Terminal Services` for RDP

Example Output:
- `ms-wbt-server`
- `Microsoft Windows RPC`

---

## Aggressive Service + OS Detection
```
sudo nmap -A -p 3389 10.0.17.59
```

`-A` includes:
- OS Detection
- Version Detection
- Script Scanning
- Traceroute

Used for:
- RDP enumeration
- SMB / NetBIOS enumeration

Note: OS detection is often inaccurate (which matched instructor notes)

---

## Scanning Multiple Ports (Comma Separated)
```
sudo nmap -sV -p 135,139,445,3389 10.0.17.59
```

Ports:
- 135 = msrpc
- 139 = netbios-ssn
- 445 = microsoft-ds (SMB)
- 3389 = RDP

---

## Aggressive Scan Against Selected Ports
```
sudo nmap -A -p 135,139,445,3389 10.0.17.59
```

Outputs included:
- `rdp-ntlm-info`
- SMBv2 info
- NetBIOS info
- SSL certificate info
- Traceroute

---

## Scripts Observed in Lab

Scripts seen automatically during `-A` scans:

- `rdp-ntlm-info`
- `smb2-time`
- `smb2-security-mode`
- `nbstat`

These provided:
- OS product version
- SMB signing status
- Domain / hostname info
- Certificate CN + validity timestamps

---

## Filtered vs Open vs Closed

Terms seen in lab:
- **open** = service is listening
- **filtered** = firewall blocks response (nmap can't tell)
- **closed** = receives RST packet

Example:
```
9999/tcp filtered abyss
3389/tcp open ms-wbt-server
```

---

## Key Takeaways from Lab 2

- Windows ICMP behavior differs (incoming allowed, outgoing blocked from Kali)
- ARP reveals hosts even without ping
- SMB & RDP expose useful network metadata
- `-A` gives a lot but is slower + noisy
- OS detection rarely accurate in lab environments
- Port ranges help discover unexpected services

---

## Commands Used in Lab (Quick Copy)
```
sudo nmap 10.0.17.59
sudo nmap -p 9999 10.0.17.59
sudo nmap -p 3389 10.0.17.59
sudo nmap -sV -p 3389 10.0.17.59
sudo nmap -A -p 3389 10.0.17.59
sudo nmap -p 1-6000 10.0.17.59
sudo nmap -sV -p 135,139,445,3389 10.0.17.59
sudo nmap -A -p 135,139,445,3389 10.0.17.59
```

---

## Useful Flags Summary

| Flag | Meaning |
|---|---|
| `-p` | Specify ports |
| `-sV` | Version detection |
| `-A` | Aggressive scan (OS + Scripts + Version + Traceroute) |
| `--top-ports` | Scan most common ports |
| `-v` | Verbose output |
| `-Pn` | Disable ping checks (if ICMP blocked) |

---
