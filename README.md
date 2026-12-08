# Enterprise Network Design — VLAN Segmentation and Static Routing

**Author:** Dean Otuya  
**Environment:** Cisco Packet Tracer  
**Project Type:** Enterprise Networking Lab

## 1. Project Overview

This project demonstrates the design, configuration, verification and troubleshooting of a segmented enterprise network using multilayer switches and static routing.

The network consists of four departmental VLANs, two multilayer switches, one central router and eight end devices.

## 2. Project Objectives

- Implement departmental VLAN segmentation.
- Configure access port assignments.
- Configure Switch Virtual Interfaces (SVIs).
- Enable Layer 3 switching and inter-VLAN routing.
- Configure routed interfaces between network devices.
- Implement static and default routing.
- Identify and prevent potential routing loops.
- Verify end-to-end connectivity using ping and traceroute.

## 3. Network Topology

![Network Topology](Screenshots/01_Network_Topology.png)

## 4. VLAN and IP Addressing Plan

| VLAN | Department | Network | Default Gateway |
|---|---|---|---|
| 10 | Management | 192.168.10.0/24 | 192.168.10.10 |
| 20 | Front Desk | 192.168.20.0/24 | 192.168.20.10 |
| 30 | Sales | 192.168.30.0/24 | 192.168.30.10 |
| 40 | IT | 192.168.40.0/24 | 192.168.40.10 |

### Routed Links

| Connection | Network | Router IP | Switch IP |
|---|---|---|---|
| R1 to Left MLS | 10.10.10.0/30 | 10.10.10.1 | 10.10.10.2 |
| R1 to Right MLS | 20.20.20.0/30 | 20.20.20.1 | 20.20.20.2 |

## 5. Multilayer Switch Configuration

### Left Multilayer Switch

- VLAN 10: Fa0/1–5
- VLAN 20: Fa0/6–10
- IP routing enabled.
- SVIs configured and operational.
- Static and default routes configured towards R1.

![VLAN Configuration](Screenshots/02A_MLS2_VLAN_Configuration.png)

![Layer 3 Routing](Screenshots/02B_MLS2_Layer3_and_Static_Routing.png)

### Right Multilayer Switch

- VLAN 30: Fa0/6–10
- VLAN 40: Fa0/1–5
- IP routing enabled.
- SVIs configured and operational.
- Static and default routes configured towards R1.

![VLAN and SVI Configuration](Screenshots/03A_SW2_VLAN_and_SVI_Configuration.png)

![Static Routing](Screenshots/03B_SW2_Static_Routing.png)

## 6. Central Router Configuration

The central router provides connectivity between the two multilayer switches using the following static routes:

```cisco
ip route 192.168.10.0 255.255.255.0 10.10.10.2
ip route 192.168.20.0 255.255.255.0 10.10.10.2
ip route 192.168.30.0 255.255.255.0 20.20.20.2
ip route 192.168.40.0 255.255.255.0 20.20.20.2
```

![Router Routing Table](Screenshots/04_R1_Static_Routing.png)

## 7. Troubleshooting and Routing Loop Prevention

During configuration verification, two unnecessary default routes were identified on R1.

Because both multilayer switches also had default routes pointing towards R1, this configuration could create a forwarding loop for unknown destinations.

The unnecessary default routes were removed:

```cisco
no ip route 0.0.0.0 0.0.0.0 10.10.10.2
no ip route 0.0.0.0 0.0.0.0 20.20.20.2
```

All required departmental static routes remained operational.

## 8. Connectivity Verification

Representative connectivity tests were performed from PC0 in the Management VLAN.

| Destination | Test | Final Packet Loss |
|---|---|---|
| 192.168.10.2 | Same VLAN | 0% |
| 192.168.20.1 | Local inter-VLAN | 0% |
| 192.168.30.1 | Remote Sales VLAN | 0% |
| 192.168.40.1 | Remote IT VLAN | 0% |

Initial ping timeouts were observed on two destinations. Subsequent tests returned zero packet loss.

![Local Connectivity](Screenshots/05A_Same_VLAN_and_Inter_VLAN_Ping.png)

![Remote Connectivity](Screenshots/05B_Remote_VLAN_Connectivity.png)

### Traceroute Verification

The verified forwarding path from Management to IT was:

```text
PC0
  |
192.168.10.10 - Left Multilayer Switch
  |
10.10.10.1 - R1
  |
20.20.20.2 - Right Multilayer Switch
  |
192.168.40.1 - PC4
```

![Final Connectivity and Traceroute](Screenshots/06_Final_Ping_and_Traceroute.png)

## 9. Skills Demonstrated

- Enterprise network design
- IPv4 addressing and subnetting
- VLAN segmentation
- Multilayer switching
- Switch Virtual Interfaces
- Inter-VLAN routing
- Static and default routing
- Routing table analysis
- Routing loop prevention
- Network troubleshooting
- Technical documentation

## 10. Project Files

- Enterprise_VLAN_Static_Routing.pkt
- Screenshots/
- README.md

## 11. Conclusion

This project successfully demonstrates departmental network segmentation and Layer 3 connectivity using multilayer switches and static routing.

Representative connectivity across all four VLANs was verified, and a potential routing loop was eliminated through routing table analysis and configuration correction.

This project forms part of my continuous professional development in network engineering and cybersecurity.
