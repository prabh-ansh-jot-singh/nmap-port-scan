# Nmap Port Scan Task

## Objective
Scan the local network for open ports to understand network exposure.

## Tools Used
- Nmap
- (Optional) Wireshark

## Steps
1. Identified local network range: 192.168.1.0/24
2. Ran TCP SYN scan with Nmap
3. Saved outputs as `scan_results.txt` (human-readable) and `scan_results.xml` (XML)
4. Screenshots taken of command and results
5. Analyzed open ports and potential risks

## Key Findings
- 192.168.1.1: ports 53, 80, 443 open
- 192.168.1.35: ports 80, 10000 open
- 192.168.1.37: ports 135, 139, 445, 3306 open

## Notes
- Ensure local network devices are authorized for scanning.
- This task demonstrates basic network reconnaissance skills.
