# Name: Vishnu Varshini M
# reg no:212223060306
# Date :24/7/2026
## Ex.-No-2-Interconnecting-Two-LANs-Using-a-Router-Basic-Router-Configuration


# Objective
To configure a router to connect two separate LANs and enable communication between them using static IP addressing.
________________________________________
# Apparatus/Tools Required
•	Cisco Packet Tracer<br>
•	2 PCs<br>
•	2 Switches<br>
•	1 Router (e.g., 1841 or 2911)<br>
•	Straight-through cables<br>
________________________________________
# Network Topology Diagram
<img width="983" height="438" alt="Screenshot 2026-07-24 111222" src="https://github.com/user-attachments/assets/b89c7ce7-9cf8-4f4a-a84e-eaf9f8f4ac79" />
<img width="1255" height="542" alt="Screenshot 2026-07-24 111125" src="https://github.com/user-attachments/assets/4e840841-1ef3-4920-9bc4-c52772b89c53" />
<img width="1212" height="617" alt="Screenshot 2026-07-24 111233" src="https://github.com/user-attachments/assets/71ed458c-a9b0-4e37-adde-2e2bdb5c6e6f" />
________________________________________

# IP Addressing Table
Device	Interface	IP Address	Subnet Mask<br>
PC0	NIC	192.168.1.10	255.255.255.0<br>
PC1	NIC	192.168.2.10	255.255.255.0<br>
Router0	FastEthernet0/0	192.168.1.1	255.255.255.0<br>
Router0	FastEthernet0/1	192.168.2.1	255.255.255.0<br>
________________________________________

# Procedure
1.	Open Cisco Packet Tracer and add 2 PCs, 2 Switches, and 1 Router.
2.	Connect each PC to a switch, and each switch to the router using straight-through cables.
3.	Assign IP addresses to both PCs according to the IP table.
4.	Configure the router interfaces:
o	FastEthernet0/0 → 192.168.1.1
o	FastEthernet0/1 → 192.168.2.1
5.	Use no shutdown on both router interfaces to activate them.
6.	Set each PC’s default gateway:<br>
o	PC0 → 192.168.1.1<br>
o	PC1 → 192.168.2.1<br>
7.	Test connectivity using ping from PC0 to PC1.<br>
________________________________________
# Commands Used (Router CLI)
bash<br>
CopyEdit<br>
Router> enable<br>
Router# configure terminal<br>
Router(config)# interface fastethernet0/0<br>
Router(config-if)# ip address 192.168.1.1 255.255.255.0<br>
Router(config-if)# no shutdown<br>

Router(config)# interface fastethernet0/1<br>
Router(config-if)# ip address 192.168.2.1 255.255.255.0<br>
Router(config-if)# no shutdown<br>
________________________________________

# Output (Screenshots)
<img width="763" height="577" alt="Screenshot 2026-07-22 110041" src="https://github.com/user-attachments/assets/871d30ba-be0c-44dd-8ad6-f26f78b4d251" />
<img width="756" height="892" alt="Screenshot 2026-07-24 110455" src="https://github.com/user-attachments/assets/733f2059-ac6b-425b-92e0-95ec15b7611b" />
<img width="1908" height="1017" alt="Screenshot 2026-07-24 111021" src="https://github.com/user-attachments/assets/051e4543-24ca-475a-aa29-de94b71c058d" />
_____________________________________

# Result
Successfully configured a router to connect two LANs. Communication between PC0 and PC1 across different networks was tested and verified.

