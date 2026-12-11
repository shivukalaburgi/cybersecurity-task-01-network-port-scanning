# cybersecurity-task-01-network-port-scanning
# Task 1: Scan Your Local Network for Open Ports

## Objective
To discover active devices and open ports on a local network using Nmap and understand potential network security risks.

## Tools Used
- Nmap
- Windows Command Prompt
- Wireshark (Optional)

## Methodology
1. Installed Nmap.
2. Identified the local IP address and network range using `ipconfig`.
3. Discovered active devices using Nmap.
4. Performed TCP SYN port scanning.
5. Identified open ports and associated services.
6. Analysed potential security risks.
7. Saved the scan results.

## Commands Used

```bash
nmap -sn NETWORK_RANGE
nmap -sS -sV NETWORK_RANGE
nmap -sS -sV NETWORK_RANGE -oN scan_results.txt
```

## Results
Add actual scan findings here, including discovered IP addresses, open ports and services.

## Security Recommendations
- Close unnecessary open ports.
- Enable firewall protection.
- Update network services regularly.
- Use strong authentication.
- Disable unused services.

## Conclusion
Successfully practised basic network reconnaissance and learned how to identify open ports and understand network service exposure using Nmap.

**Note:** Scanning was performed only on an authorized local network.
