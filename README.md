# Segmented Corporate Office Network (VLAN + ACL) 🌐🔒

A hands-on enterprise network architecture designed, configured, and verified in **Cisco Packet Tracer**. This project demonstrates network segmentation using **802.1Q VLANs**, **Router-on-a-Stick** inter-VLAN routing, and **Extended IP Access Control Lists (ACL)** to isolate guest traffic from internal corporate resources.

![Network Topology](image_1.png)

## 🏗️ Network Architecture & IP Addressing Plan

The infrastructure is built around a **Cisco 1941 Router (`HQ-Core-Router`)** and a **Cisco 2960-24TT Switch (`HQ-Access-Switch`)**, segmented into two logical broadcast domains:

| Zone / Department | VLAN ID | Network / Subnet | Default Gateway | Assigned Devices |
| :--- | :---: | :--- | :--- | :--- |
| **IT Management & CORP** | `VLAN 10` | `192.168.10.0/24` | `192.168.10.1` | `IT-Manager` (`.2`), `Accounting-PC` (`.3`), `HR-Specialist` (`.4`), `CORP-Printer-Main` (`.5`), `CORP-Printer-Admin` (`.6`) |
| **GUEST Zone** | `VLAN 20` | `192.168.20.0/24` | `192.168.20.1` | `Guest-Terminal-1` (`.2`), `Guest-Terminal-2` (`.3`) |

## 🛡️ Security & Traffic Control Policy

- **Trunking (`802.1Q`):** Switch port `FastEthernet0/1` operates in `trunk` mode carrying tagged `VLAN 10` and `VLAN 20` traffic to `HQ-Core-Router` (`GigabitEthernet0/0.10` & `GigabitEthernet0/0.20`).
- **Guest Isolation (`Extended ACL`):** An inbound Extended ACL (`BLOCK_CORP`) is applied on `GigabitEthernet0/0.20` to deny all IP traffic from `192.168.20.0/24` (`GUEST`) to `192.168.10.0/24` (`CORP`), protecting internal workstations and shared corporate printers from unauthorized access.

## ✅ Verification & Testing

End-to-end connectivity and security policies were verified using ICMP echo requests and Packet Tracer Simple PDU tests:
- **Authorized Internal Traffic:** `IT-Manager` → `CORP-Printer-Admin` (**Successful**, `0% packet loss`)
- **Blocked Unauthorized Traffic:** `Guest-Terminal-1` → `CORP-Printer-Main` (**Failed / Blocked by ACL**)

![PDU Verification Results](image_3.png)

## 📂 Repository Contents
- `project.pkt` — Complete Cisco Packet Tracer simulation file.
- `image_1.png` — Segmented network topology diagram.
- `image_2.png` — Full Packet Tracer workspace overview.
- `image_3.png` — PDU verification & ACL blocking test results.
