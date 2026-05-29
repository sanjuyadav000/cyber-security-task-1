# cyber-security-task-1
# Task 1: Scan Your Local Network for Open Ports

## Objective
To discover open ports on devices in the local network using Nmap.

## Tool Used
- Nmap

## Command Used
nmap -sS 192.168.56.0/24

## Results

| IP Address | Open Ports |
|------------|-----------|
| 192.168.56.1 | 135, 139, 445 |

## Port Details
- Port 135: Microsoft RPC
- Port 139: NetBIOS Session Service
- Port 445: SMB File Sharing

## Potential Risks
- Unauthorized file sharing access
- Information disclosure
- SMB vulnerabilities

## Conclusion
Successfully performed a TCP SYN scan using Nmap and identified open ports on the local network.
