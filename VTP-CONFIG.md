![Screenshot 2024-12-23 221105](https://github.com/user-attachments/assets/f9c44eaf-cbc0-420f-a7a0-e8a7fc1242e1)

VTP makes it possible to make configuration changes on one or more switches and automatically the configs are copied to all other switches in the same VLAN domain.

-A VLAN created on a VTP server switch is automatically advertised to all switches inside the same VTP domain
Requirement for VTP switch config:
1.	A switch has to be configured as VTP server or VTP client
2.	The VTP domain has to be the same on both switches
3.	If present the VTP domain password has to be the same
4.	VTP version have to match
5.	The link between the switches has to be a trunk link 

VTP client mode – VTP client switch cannot change its VLAN config (cannot create or delete VLANs) but can passes and forward VLANs

VTP Server mode – VTP server mode can create and delete VLANs. This is the default mode for cisco switch

DOMAIN ,PASSWORD AND VERSION SHOULD BE THE SAME IN ALL SWITCHES


