# DNS Enumeration

## DNS Port Scanning (TCP 53)
For this I wrote a script that scans a /24 network and looks for hosts that has a specific port open for this lab it was port 53.

**Script:**
- dnsportscanner.sh  
https://github.com/suatgungor/SEC-335-Ethical-Hacking-Penetration-Testing-/blob/main/dnsportscanner.sh

**Description:**
this script will look through each ip in the network provided and try to connect to a tcp 53 port if it succeeds then it means its running a dns server and will get put to a output file.

---

## DNS Reverse Lookup Script
This is just a reverse DNS lookup script on a specific DNS server that the user inputs.

**Script:**
- dns-resolver.sh  
https://github.com/suatgungor/SEC-335-Ethical-Hacking-Penetration-Testing-/blob/main/dns_resolver.sh

**Description:**
The script just does a reverse lookup on a /24 network by using nslookup and shows hostnames when there is a PTR record present.

---

## Nmap DNS Discovery
I also worked with nmap to identify DNS servers on the network, find out the hostnames of IP addresses without scanning the hosts, and also performed a dns zone transfer on a misoncfigured DNS server (zonetransfer.me).

**Command used:**
```bash
nmap -n -Pn -p 53 --open 10.0.5.0/24 -oG dns-servers2.txt

nmap -sL --dns-servers 10.0.5.22 10.0.5.0/24

dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt
```