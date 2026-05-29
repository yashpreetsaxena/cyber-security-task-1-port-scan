# Task 1: Scan Your Local Network for Open Ports

## Objective

To discover open ports on devices in a local network and understand network exposure using Nmap.

## Tools Used

* Nmap
* Windows Command Prompt
* Wireshark (Optional)

## Local Network Information

* IPv4 Address: 10.99.219.243
* Subnet Mask: 255.255.255.0
* Default Gateway: 10.99.219.151
* Network Range: 10.99.219.0/24

## Command Used

```bash
nmap -sS 10.99.219.0/24
```

## Scan Results

### Active Hosts Found

| IP Address    | Status | Open Ports          |
| ------------- | ------ | ------------------- |
| 10.99.219.62  | Active | None (Filtered)     |
| 10.99.219.124 | Active | None                |
| 10.99.219.151 | Active | 53                  |
| 10.99.219.243 | Active | 135, 139, 445, 3306 |

## Open Ports and Services

| Port | Service            | Description                     |
| ---- | ------------------ | ------------------------------- |
| 53   | DNS                | Domain Name System              |
| 135  | MSRPC              | Microsoft Remote Procedure Call |
| 139  | NetBIOS-SSN        | Windows File Sharing            |
| 445  | Microsoft-DS (SMB) | File and Printer Sharing        |
| 3306 | MySQL              | Database Service                |

## Security Risk Analysis

### Port 53 (DNS)

* Used for domain name resolution.
* Commonly found on routers and gateways.
* Low risk when properly configured.

### Port 135 (MSRPC)

* Used by Windows services.
* Can be targeted if exposed externally.
* Should be protected by firewall rules.

### Port 139 (NetBIOS)

* Legacy Windows networking service.
* May expose system information.
* Should be disabled if not required.

### Port 445 (SMB)

* Used for file and printer sharing.
* Frequently targeted by malware and ransomware.
* Should never be exposed to the public internet.

### Port 3306 (MySQL)

* Database service.
* Requires strong authentication.
* Access should be restricted to trusted hosts.

