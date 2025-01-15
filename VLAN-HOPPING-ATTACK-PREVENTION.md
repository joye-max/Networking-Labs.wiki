![Screenshot 2025-01-15 174023](https://github.com/user-attachments/assets/709fb330-640b-4e9e-a8e9-2a08b13d3616)

VLAN HOPPING ATTACK

Virtual local area network hopping (VLAN hopping) is a method of attacking the network resources of the VLAN by sending packets to a port not usually accessible from an end system. The main goal of this form of attack is to gain access to other VLANs on the same network.

OCCURS THROUGH

Double TTagging—ttacks occur when threat actors add and modify tags on the ethernet frame. This approach enables the sending of packets through VLAN as the native untagged VLAN on the trunk and take advantage of several switches that process tags.

Switch Spoofing: occurs when the attacker sends Cisco’s dynamic Trunking Protocol (DTP) packets to negotiate a trunk with a switch. It is possible when using dynamic auto or dynamic desirable default switch modes. Once there is a trunk connected to the computer, the attacker gains access to all VLANs. This is a misconfiguration, as interfaces should not be configured to use the dynamic switch port modes.

Preventing double tagging includes three steps:

-	Hosts should not be put on the default VLAN or VLAN 1

-	The native VLAN on every trunk port must be an unused VLAN ID

-	Explicit tagging of the native VLAN should be enabled for all trunk ports.


If an attacker wants to connect to a switch port and they want to negotiate to allow access to multiple vVLANs, then this nonnegotiate command is issued, and the port will not participate in sending CDP or DTP frames that are mainly used for forming trunk interfaces.
