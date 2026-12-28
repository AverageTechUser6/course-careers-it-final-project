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

**Purpose:** Checks whether DNS can translate a domain name into an IP address.

## 4. Clear DNS Cache
**Command:** ipconfig /flushdns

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

