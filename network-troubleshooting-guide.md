# Windows Network Troubleshooting Guide
## Project Overview
This project demonstrates basic windows network troubleshooting skiils 
using built-in command-line tools.

## Tools Used
- Windows Command Prompt
- ipconfig
- ping
- nslookup
- ipconfig /flushdns
- Github

## 1. IP Configuration
**Command:** ipconfig

**Purpose:** Displays the computer's IP address, subnet mask, and default gateway.

## 2. Network Connectivity
**Command:** ping 8.8.8.8

**Purpose:** Tests connectivity between your computer and an external network destination.

## 3. DNS Lookup
**Command:** nslookup google.com
Results:
- DNS Server: cdns01.comcast.net
- DNS Server Address: 75.75.75.75
- Domain Resolved: google.com
- IPv4 Address: 142.251.211.46
- IPv6: Address: 2607:f8b0:4009:812:200e
 
  Outcomme:
  The DNS lookup successfully resolved google.com into IPv4
  and IPv6 addresses. This confirms that the DNS server was able
  to translate the domain name into IP addresses.

**Purpose:** Checks whether DNS can translate a domain name into an IP address.

## 4. Clear DNS Cache
**Command:** ipconfig /flushdns
Results:
Successfully flushed the DNS Resolver Cache.

Outcome:
The command successfully cleared the Windows DNS resolver cache.
Administrator privileges were required to perform this operation. This demonstrates
how to clear locally stored DNS records during network troubleshooting.

**Purpose:** Clears stored DNS records to help resolve certain DNS-related problems.

## Conclusion

These commands are essential tools for diagnosing common Windows networking problems. I used
commands such as ipconfig, ping, nslookup, and ipconfig /flushdns to examine network configuration,
test connectivity, and understand DNS troubleshooting.

These exercises helped develop practical troubleshooting skills and a better undertsatanding of how computers 
communicate over anetwork.


## Network Test Results
### 1. Ping Test
**Command:** 
  ping 8.8.8.8
  
**Results:**
- Packets Sent: 4
- Packets Received: 4
- Packets Lost: 0
- Packet Loss: 0%
- Average Response Time: 23 ms

**Analysis** The ping test was successful. All four packets were
received, indicating successful network connectivity to the destination.

