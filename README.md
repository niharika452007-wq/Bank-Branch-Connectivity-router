# Bank-Branch-Connectivity-router
## 1. Overview

A **Bank Branch Connectivity Network** designed using Cisco Packet Tracer. It connects two different LAN (Local Area Network) segments through a central router.

Each LAN contains a switch and two PCs. The router enables communication between both networks using different IP address ranges and subnet masks.

## 2. Objectives

- To design a simple bank branch network topology.
- To connect multiple computers using switches.
- To configure IP addresses and subnet masks.
- To configure default gateways for all PCs.
- To enable communication between two different networks using a router.
- To understand basic LAN connectivity and inter-network routing.

## 3. Network Topology

The network consists of the following devices:

| Device          | Quantity | Purpose                         |
| --------------- | -------: | ------------------------------- |
| Router          |        1 | Connects two different networks |
| Switches        |        2 | Connect multiple computers      |
| PCs             |        4 | Represent client computers      |
| Ethernet Cables |        6 | Establish network connections   |

### Network Structure

- Router0 is the central networking device.
- Switch0 connects PC0 and PC1.
- Switch1 connects PC2 and PC3.
- Both switches are connected to Router0.
- The router provides communication between the two LANs.

## 4. IP Addressing Configuration

### Router Configuration

| Interface        | IP Address   | Subnet Mask   |
| ---------------- | ------------ | ------------- |
| FastEthernet 0/0 | 172.10.11.1  | 255.255.0.0   |
| FastEthernet 1/0 | 192.168.10.1 | 255.255.255.0 |

### PC Configuration

| PC  | IP Address    | Subnet Mask   | Default Gateway |
| --- | ------------- | ------------- | --------------- |
| PC0 | 172.10.11.6   | 255.255.0.0   | 172.10.11.1     |
| PC1 | 172.10.11.7   | 255.255.0.0   | 172.10.11.1     |
| PC2 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1    |
| PC3 | 192.168.10.12 | 255.255.255.0 | 192.168.10.1    |

## 5. Working Process

1. Two separate LAN networks are created using two switches.
2. PC0 and PC1 are connected to Switch0.
3. PC2 and PC3 are connected to Switch1.
4. Both switches are connected to the central router.
5. The router interfaces are configured with their respective IP addresses and subnet masks.
6. Each PC is assigned a unique IP address.
7. The default gateway of each PC is configured using the corresponding router interface IP address.
8. The router forwards packets between the two networks, allowing communication between devices in different LANs.

## 6. Testing and Verification

Network connectivity can be verified using the **Ping Command** in Cisco Packet Tracer.

Example commands:

```bash
ping 172.10.11.7
ping 192.168.10.11
ping 192.168.10.12
```

- PC0 to PC1: Tests communication within the first LAN.
- PC0 to PC2: Tests communication between different LANs.
- PC0 to PC3: Tests connectivity with another device in the second LAN.

Successful ping replies indicate that the corresponding network connectivity is working.

## 7. Advantages

- Provides communication between two different LANs.
- Centralized network connectivity through a router.
- Easy network management and troubleshooting.
- Supports multiple computers.
- Demonstrates basic routing concepts.
- Can be extended to support additional departments or branches.

## 8. Conclusion

The Bank Branch Connectivity project demonstrates how two separate LAN networks can be connected using a central router and switches. By configuring appropriate IP addresses, subnet masks, and default gateways, communication between devices in different networks can be established.

This project provides practical knowledge of network topology, IP addressing, LAN connectivity, and basic routing using Cisco Packet Tracer.

## 9. Tools Used

- **Software:** Cisco Packet Tracer
- **Networking Devices:** Router, Switches, PCs
- **Networking Concepts:** LAN, IP Addressing, Subnetting, Default Gateway, Routing

---

