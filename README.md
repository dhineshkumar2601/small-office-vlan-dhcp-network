# Small Office Network – VLAN, DHCP & Inter-VLAN Routing

## Project Overview

This project demonstrates the design and configuration of a small office network using **Cisco Packet Tracer**. The network is divided into two departments, HR and IT, using VLANs to provide logical network segmentation.

A Cisco 2911 router is configured with Router-on-a-Stick to enable communication between VLANs. DHCP is implemented to automatically assign IP addresses to connected PCs.

## Network Topology

The network consists of:

- 1 Cisco 2911 Router
- 1 Cisco 2960 Switch
- 4 End Devices (PCs)
- 2 VLANs (HR and IT)
- 1 Router-to-Switch 802.1Q trunk link

## Network Design

| Device | Interface | VLAN | IP Address |
|---|---|---|---|
| Router | G0/0.10 | VLAN 10 | 192.168.10.1 |
| Router | G0/0.20 | VLAN 20 | 192.168.20.1 |
| PC0 | Fa0/1 | VLAN 10 | 192.168.10.2 |
| PC1 | Fa0/2 | VLAN 10 | 192.168.10.3 |
| PC2 | Fa0/3 | VLAN 20 | 192.168.20.2 |
| PC3 | Fa0/4 | VLAN 20 | 192.168.20.3 |

### VLAN Configuration

| VLAN ID | VLAN Name | Network Address | Default Gateway |
|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |

## Technologies & Concepts Used

- Cisco Packet Tracer
- VLAN Configuration
- Access Port Configuration
- Trunk Port Configuration
- IEEE 802.1Q Encapsulation
- Router-on-a-Stick
- Inter-VLAN Routing
- DHCP Configuration
- IPv4 Addressing and Subnetting
- Network Connectivity Testing
- Basic Network Troubleshooting

## Configuration Highlights

### 1. VLAN Creation

Created two separate VLANs for HR and IT departments.

```cisco
vlan 10
name HR
exit

vlan 20
name IT
exit
```

### 2. Access Port Configuration

Assigned switch ports to their respective VLANs.

```cisco
interface range fastEthernet 0/1-2
switchport mode access
switchport access vlan 10
exit

interface range fastEthernet 0/3-4
switchport mode access
switchport access vlan 20
exit
```

### 3. Trunk Configuration

Configured the switch-to-router connection as an 802.1Q trunk.

```cisco
interface gigabitEthernet 0/1
switchport mode trunk
```

### 4. Router-on-a-Stick Configuration

Configured router subinterfaces to support communication between VLANs.

```cisco
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit

interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit
```

### 5. DHCP Configuration

Configured separate DHCP pools for both departments.

```cisco
ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.20.1

ip dhcp pool HR
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8
exit

ip dhcp pool IT
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 8.8.8.8
exit
```

## Testing & Verification

Connectivity was tested using the `ping` command from the PCs.

| Source | Destination | Result |
|---|---|---|
| PC0 (HR) | PC1 (HR) | Successful |
| PC0 (HR) | PC2 (IT) | Successful |
| PC2 (IT) | PC0 (HR) | Successful |
| PC0 (HR) | PC3 (IT) | Successful |

**Final Connectivity Test:**

- Packets Sent: 4
- Packets Received: 4
- Packet Loss: 0%
- Inter-VLAN Communication: Successful

## Verification Commands

The following Cisco IOS commands were used to verify the network configuration.

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
show ip dhcp binding
show running-config
```

## Project Outcomes

Through this practical implementation, I gained hands-on experience with:

- Creating and managing VLANs.
- Configuring access and trunk ports on Cisco switches.
- Implementing Router-on-a-Stick inter-VLAN routing.
- Configuring DHCP for automatic IP allocation.
- Verifying network connectivity between different VLANs.
- Performing basic network troubleshooting using Cisco IOS commands.

## Project File

The Cisco Packet Tracer `.pkt` file is included in this repository for practical demonstration.

## Author

**Dhineshkumar B.**

- LinkedIn: https://linkedin.com/in/hey-im-dk
- GitHub: https://github.com/dhineshkumar2601

---

*This project was developed as part of my hands-on learning journey in Computer Networking and CCNA preparation.*
