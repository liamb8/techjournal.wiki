# **Lab 1-2**

# **Lab 2-2**
Helpful commands: https://hackertarget.com/nmap-cheatsheet-a-quick-reference-guide/
### Nmap Commands For Host Discovery:
* `nmap 192.168.4.1 (IP Address) -F (Fast Scan)` - gets open ports helpful when ICMP is blocked
* Spacebar let you see the status of a current running scan
* `nmap -iL ipaddress.txt` - Lets you scan targets from a text file
* `nmap -sS 192.168.4.1` - TCP SYN Scan
* `nmap -A 192.168.4.1` - OS Detection Scan
* `nmap -sV -p 1-1000 192.168.4.1` - Using -sV will detect services on the network and -p is the port or port range
