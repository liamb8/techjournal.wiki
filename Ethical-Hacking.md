# **Lab 1-2**
### **Google Hacking:**
Using Google to search for information about companies is a useful way to find information on possible targets to possibly social engineer or phish your way into their system. Sometimes companies may even leave text files or databases open on the internet for any potential attacker to get into. 

### **Example of Commands:** 
* `website:champlain.edu file:pdf`
* `website:champlain.edu intext:password`
* `website:champlain.edu intitle:Cybersecurity inurl:Program`

Useful Site For Extra Commands: https://ahrefs.com/blog/google-advanced-search-operators/

# **Lab 2-2**
Helpful commands: https://hackertarget.com/nmap-cheatsheet-a-quick-reference-guide/
### Nmap Commands For Host Discovery:
* `nmap 192.168.4.1 (IP Address) -F (Fast Scan)` - gets open ports helpful when ICMP is blocked
* Spacebar let you see the status of a current running scan
* `nmap -iL ipaddress.txt` - Lets you scan targets from a text file
* `nmap -sS 192.168.4.1` - TCP SYN Scan
* `nmap -A 192.168.4.1` - OS Detection Scan
* `nmap -sV -p 1-1000 192.168.4.1` - Using -sV will detect services on the network and -p is the port or port range
* `nmap -sT 192.168.4.1` - 
* `nmap -sL 192.168.4.1` - 
* `nmap -sn 192.168.4.1` -
* `nmap -p 1-1000` - 
* `nmap -PS 192.168.4.1` -
