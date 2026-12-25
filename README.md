# Enterprise Network with Centralized DHCP, DNS & Web Services

## 📌 Project Overview
This project expands on departmental network segmentation by integrating centralized network services (**DHCP**, **DNS**, and **HTTP/Web Server**) in **Cisco Packet Tracer**. The network separates users into **IT (VLAN 10)**, **HR (VLAN 20)**, and **Servers (VLAN 30)**, utilizing **Router-on-a-Stick** for Inter-VLAN routing and **DHCP Relay (`ip helper-address`)** to dynamically assign IP addresses across different subnets.
## 🛠️ Technologies & Protocols Used
* **Simulation Tool:** Cisco Packet Tracer
* **Devices:** Cisco 2911 Router (`R1`), Cisco 2960-24TT Switch (`SW1`), Server-PT (`Server0`), End-User PCs
* **Networking Concepts & Services:**
  * VLAN Segmentation (`VLAN 10`, `VLAN 20`, `VLAN 30`) & IEEE 802.1Q Trunking
  * Inter-VLAN Routing (Sub-interfaces)
  * **DHCP & DHCP Relay Agent (`ip helper-address`)** for automated cross-subnet IP allocation
  * **DNS (Domain Name System)** for internal hostname resolution (`mycompany.com`)
  * **HTTP/HTTPS Web Server** hosting internal web services
## 🗺️ Network Topology
![Network Topology](topology.png)
## 📊 IP Addressing & VLAN Scheme

| Device | Interface | VLAN | Department / Role | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R1 (Router)** | `Gig0/0.10` | VLAN 10 | IT Gateway | `192.168.10.1` | `255.255.255.0` | N/A |
| **R1 (Router)** | `Gig0/0.20` | VLAN 20 | HR Gateway | `192.168.20.1` | `255.255.255.0` | N/A |
| **R1 (Router)** | `Gig0/0.30` | VLAN 30 | Servers Gateway | `192.168.30.1` | `255.255.255.0` | N/A |
| **Server0** | `FastEthernet0` | VLAN 30 | DHCP / DNS / Web | `192.168.30.10` | `255.255.255.0` | `192.168.30.1` |
| **PC0** | `FastEthernet0` | VLAN 10 | IT Client (DHCP) | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| **PC1** | `FastEthernet0` | VLAN 20 | HR Client (DHCP) | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |

## ⚙️ Key Configuration Highlights

### 1. Switch (`SW1`)
* Configured `VLAN 10` (IT), `VLAN 20` (HR), and `VLAN 30` (Servers).
* Assigned access ports (`Fa0/1`–`Fa0/3`) and configured `Gig0/1` as an **802.1Q Trunk**.
*(See [`switch-config.txt`](switch-config.txt))*

### 2. Router (`R1`)
* Configured sub-interfaces (`Gig0/0.10`, `Gig0/0.20`, `Gig0/0.30`) for Inter-VLAN routing.
* Applied `ip helper-address 192.168.30.10` on `Gig0/0.10` and `Gig0/0.20` to forward DHCP broadcasts from client VLANs to the centralized server in `VLAN 30`.
*(See [`router-config.txt`](router-config.txt))*

### 3. Server Services (`Server0`)
* **DHCP:** Configured separate address pools (`IT_pool` and `HR_pool`) distributing IP addresses, subnet masks, default gateways, and the DNS server address (`192.168.30.10`).
* **DNS:** Added an `A Record` mapping `mycompany.com` to `192.168.30.10`.
* **HTTP:** Enabled web services to serve internal pages over the network.

## ✅ Verification & Testing

### 1. Dynamic IP & DNS Resolution (`ipconfig /all` & `ping`)
Verified that `PC0` automatically received its IP configuration via DHCP and resolved `mycompany.com` to `192.168.30.10`.
![DHCP and DNS Verification](dns-ping-test.png)

### 2. Internal Web Server Access
Verified end-to-end application layer connectivity by accessing `http://mycompany.com` from the client web browser.
![Web Browser Verification](web-test.png)
## 📂 Repository Files
* [`dhcp-dns-web-project.pkt`](dhcp-dns-web-project.pkt) — Cisco Packet Tracer simulation file.
* [`router-config.txt`](router-config.txt) — Complete running configuration for `R1`.
* [`switch-config.txt`](switch-config.txt) — Complete running configuration for `SW1`.
* [`topology.png`](topology.png) — Screenshot of the network diagram.
* [`dns-ping-test.png`](dns-ping-test.png) — Screenshot of DHCP IP assignment and DNS ping test.
* [`web-test.png`](web-test.png) — Screenshot of the internal web page loading via `mycompany.com`.
