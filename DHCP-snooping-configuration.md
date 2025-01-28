![DHCP snooping configuration](https://github.com/user-attachments/assets/fbd320f6-ac7c-46c7-9a4d-9ae749102b97)

DHCP Snooping configuration

-	DHCP Snooping is a security technology on a layer 2 network switch that can prevent unauthorized access to the network.

-	It is a protection from untrusted hosts that want to become DHCP servers. DHCP snooping works as a protection from man-in-the-middle attacks.

-	DHCP itself operates on layer 3 of the OSI layer while DHCP snooping on layer 2 devices to filter the traffic that is coming from DHCP clients.

-	To protect the host within the organization’s network to establish a connection from unauthorized rogue DHCP servers, we need to configure DHCP snooping on the layer 2 switch where the unauthorized hosts are connected. 


DHCP SNOOPING TRUSTED AND UNTRUSTED PORTS

In Cisco switches, DHCP snooping is enabled manually. Trusted ports should be manually configured, and the rest of the unconfigured ports are considered untrusted ports. Most devices connected to trusted ports are routers, switches, and servers. DHCP clients like PCs and laptops are commonly connected to an untrusted port.
