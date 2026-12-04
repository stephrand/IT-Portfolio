## Cisco SG350-28P — Initial Administrative Access

### Objective / Component
Establish administrative access to a factory-reset Cisco managed switch for a dedicated networking homelab.

### Environment / Hardware
- Cisco SG350-28P Gigabit PoE Managed Switch
- Ubuntu Linux administration workstation
- TP-Link 8-port unmanaged switch (existing home network)
- Cisco management IP: `192.168.1.254`
- Physically isolated lab environment

### Problem / Error
Unable to initially access the switch's web-based management interface. Ubuntu did not have an established wired connection profile.

### Root Cause
The isolated network lacked automatic IP address assignment, requiring manual IPv4 configuration on the administration workstation.

### Resolution Steps
1. Connected the Ubuntu workstation directly to the Cisco switch via Ethernet.
2. Created a dedicated wired network profile in Ubuntu.
3. Configured a static IPv4 address within the switch's management subnet.
4. Left the default gateway and DNS unconfigured on the dedicated lab connection.
5. Successfully accessed the Cisco web management interface.
6. Replaced the default administrative username and password.

### Lessons Learned
- Established direct management access using static IPv4 addressing without relying on DHCP.
- Reduced security risks by replacing default credentials and maintaining physical network isolation during initial deployment.

### Status
Completed — Administrative access established successfully.
