# Enterprise SD-WAN Lab – FortiGate & EVE-NG

## Project Overview

This project demonstrates the design, configuration, and testing of a FortiGate-based SD-WAN solution using EVE-NG.

The lab implements Dual WAN connectivity, intelligent traffic steering, performance-based health monitoring, VLAN segmentation, and automatic WAN failover.

The objective is to provide resilient Internet connectivity while applying different WAN selection strategies to different internal VLANs.

## Network Architecture

The network consists of:

- FortiGate Firewall (FortiGate VM)
- Two WAN connections (Internet and NAT)
- Internal Layer 2 switching
- Three segmented VLANs
- EVE-NG virtual lab environment

## Network Topology

![SD-WAN Network Topology](Screenshots/Network-Topology.png)

## IP Addressing & VLAN Design

| VLAN | Network | Gateway | Purpose |
|---|---|---|---|
| VLAN 10 | 192.168.10.0/24 | 192.168.10.1 | User Network 1 |
| VLAN 20 | 192.168.20.0/24 | 192.168.20.1 | User Network 2 |
| VLAN 30 | 192.168.30.0/24 | 192.168.30.1 | User Network 3 |

All VLAN interfaces are configured as 802.1Q subinterfaces on FortiGate port3.

## Dual WAN Configuration

| Interface | IP Address | Gateway | Description |
|---|---|---|---|
| port1 | 192.168.1.99/24 | 192.168.1.1 | Internet |
| port2 | 192.168.2.131/24 | 192.168.2.2 | NAT |

Both WAN interfaces are members of the `Wahba-SDWAN` SD-WAN zone.

## SD-WAN Configuration

### 1. Health Check & Performance SLA

- Health Check Name: Ping
- Probe Server: 8.8.8.8
- Monitored Members: WAN1 and WAN2
- Latency Threshold: 100 ms
- Jitter Threshold: 100 ms

### 2. SD-WAN Rules

| Rule | Source VLAN | Mode | WAN Selection |
|---|---|---|---|
| VLAN10_Rule | VLAN 10 | Priority | WAN1 → WAN2 |
| VLAN20-Rule | VLAN 20 | Priority | WAN2 → WAN1 |
| VLAN30-Rule | VLAN 30 | Load Balance | WAN1 + WAN2 |

### 3. Traffic Steering

- VLAN 10 prefers WAN1 as its primary Internet connection.
- VLAN 20 prefers WAN2 as its primary Internet connection.
- VLAN 30 uses Round Robin session-based load balancing across both WAN links.

## Firewall Policies

Three firewall policies were configured to allow Internet access:

- VLAN10 → Wahba-SDWAN
- VLAN20 → Wahba-SDWAN
- VLAN30 → Wahba-SDWAN

Source NAT is enabled on all three policies.

## Testing & Verification

### 1. WAN Failover Test

WAN1 (port1) was manually disabled to simulate an Internet link failure.

Health-check results:

- WAN1: Dead, 100% packet loss.
- WAN2: Alive, 0% packet loss.

The SD-WAN service diagnostics confirmed that WAN2 was selected for all three VLAN rules.

### 2. WAN Recovery Test

After re-enabling WAN1:

- WAN1 returned to Alive state.
- WAN1 packet loss returned to 0%.
- WAN2 remained Alive with 0% packet loss.
- Both WAN links satisfied the configured performance SLA.

### 3. VLAN Traffic Steering Verification

FortiView Sessions was used to verify the actual egress interface for each VLAN.

| VLAN | Observed Egress Interface | Result |
|---|---|---|
| VLAN 10 | Internet (port1) | PASS |
| VLAN 20 | NAT (port2) | PASS |
| VLAN 30 | Internet (port1) and NAT (port2) | PASS |

### 4. Load Balancing Verification

Multiple ICMP sessions from VLAN 30 to 8.8.8.8 were observed using both WAN interfaces.

The FortiView Sessions monitor confirmed session distribution across WAN1 and WAN2.

## Screenshots & Evidence

### VLAN 10 – WAN1 Priority
![VLAN 10 WAN1](Screenshots/VLAN10-WAN1.png)

### VLAN 20 – WAN2 Priority
![VLAN 20 WAN2](Screenshots/VLAN20-WAN2.png)

### VLAN 30 – Load Balancing
![VLAN 30 Load Balancing](Screenshots/VLAN30-Load-Balancing.png)

### WAN Failover
![WAN Failover](Screenshots/WAN-Failover.png)

### WAN Recovery
![WAN Recovery](Screenshots/WAN-Recovery.png)

## Technologies & Tools

- FortiGate Firewall
- FortiOS 7.0
- EVE-NG
- VLANs (802.1Q)
- SD-WAN
- Dual WAN
- Performance SLA
- WAN Failover
- Session-based Load Balancing
- FortiView Sessions

## Lab Files

The EVE-NG lab file is available in the `SD-WAN.zip` archive.

## Security Notice

This repository is intended for educational and lab demonstration purposes.

Sensitive configuration data, passwords, private keys, and production credentials should not be published in a public repository.

## Project Status

Core SD-WAN configuration and traffic-steering tests completed successfully.

WAN failure detection, failover to the secondary link, link recovery, and VLAN-based traffic steering were verified in the lab.

---

**Author:** Wahba74  
**Project:** Enterprise SD-WAN Lab  
**Environment:** EVE-NG / FortiGate VM
