![IPSG + DAI + DHCP snooping config](https://github.com/user-attachments/assets/64277b9b-f904-47e1-b5b8-1cd1a2932382)

DYNAMIC ARP INSPECTION + IP SOURCE GUARD CONFIG

-	Dynamic ARP inspection is a security feature that rejects invalid and malicious ARP packets.

-	The feature prevents a class of man-in-the-middle attacks, where an unfriendly station intercepts traffic for other stations by poisoning the ARP caches of its unsuspecting neighbors.

-	DAI relies on DHCP snooping.

-	When DAI is enabled, the switch drops the ARP packet if the sender MAC address and sender IP address do not match an entry in the DHCP snooping bindings database.

-	IP source guard prevents IP and MAC address spoofing attacks on untrusted layer two interfaces.

-	When IP source guard is enabled, all traffic is blocked except for DHCP packets. Once the host gets an IP address through DHCP, only the DHCP-assigned source IP address is permitted.

-	Source Guard is not a standalone tool; it relies on the information in the DHCP snooping databases to do its work. We can only use this on layer two (access and trunk) interfaces, and it only works inbound.

