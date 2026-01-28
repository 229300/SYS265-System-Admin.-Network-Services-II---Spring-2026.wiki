<img width="1253" height="220" alt="image" src="https://github.com/user-attachments/assets/b7aecf02-bb37-4d06-820d-cdc549a0c456" />

<img width="376" height="227" alt="image" src="https://github.com/user-attachments/assets/f983e0ca-7b14-45c5-8c1d-dc8ff4636887" />

* I'm going to try pfsense first

1. Navigate to pfsense (https://10.0.5.2)
2. Services --> DHCP Server --> Make sure I'm on the LAN tab
3. Check the box: **Enable DHCP server on LAN interface**
4. Navigate to and Set Address Pool Range: **10.0.5.150 - 10.0.5.175**
5. Navigate to the Gateway field --> In the Gateway field, enter the firewall's LAN IP address: **10.0.5.2**
6. Navigate to and configure DNS Servers: **10.0.5.5**
7. Make sure the subnet mask is /24
8. Scroll to the bottom and click **Save**
9. Then click **Apply Changes**
10. <img width="1041" height="141" alt="image" src="https://github.com/user-attachments/assets/429f3b47-ee65-4c83-babc-7ed124d9cafb" />
11. Navigate to **Control Panel** --> Ethernet properties --> TCP/IPv4 Properties:<img width="442" height="503" alt="image" src="https://github.com/user-attachments/assets/70fb25bd-9afe-4502-9a00-0999a4ae05d5" />
12. Change **Use the following IP address** to **Obtain an IP address automatically**:<img width="442" height="504" alt="image" src="https://github.com/user-attachments/assets/8fb32fb8-27dc-40a7-9dae-06351fddf72e" />
13. Open Powershell and execute the following commands:
* ipconfig /release
* ipconfig /renew
* ipconfig /all

##### If I get this error it means I still have a static IP address configured instead of being set to **obtain an IP automatically** in TCP/IPv4 Properties:
<img width="733" height="153" alt="image" src="https://github.com/user-attachments/assets/3ccd9382-3a41-46c6-85f0-e379a17ade0f" />

### Deliverable 1
##### Should look like:
<img width="781" height="697" alt="image" src="https://github.com/user-attachments/assets/4ee94570-e9cb-445d-b4c0-e1c2c2a61a7a" /><img width="916" height="695" alt="image" src="https://github.com/user-attachments/assets/88c78fe0-6179-4d56-a71c-12bf30771370" />

### Deliverable 2
<img width="1902" height="1420" alt="image" src="https://github.com/user-attachments/assets/0b671201-f023-45c8-8363-68a84c222c86" />
