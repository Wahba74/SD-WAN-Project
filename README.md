# Enterprise SD-WAN Lab – FortiGate & EVE-NG

## Project Overview

This project demonstrates the design, configuration, and testing of a FortiGate-based SD-WAN solution using EVE-NG.

The lab implements Dual WAN connectivity, intelligent traffic steering, performance-based health monitoring, VLAN segmentation, and automatic WAN failover.

The objective is to provide resilient Internet connectivity while applying different WAN selection strategies to different internal VLANs.

## Results at a Glance

| Check | Expected | Observed | Result |
|---|---|---|---|
| Health check `Ping` → 8.8.8.8 (SLA: 100 ms latency / 100 ms jitter) | Both WAN members alive and inside the SLA | WAN1 0.00% loss, 43.44 ms latency, 0.45 ms jitter · WAN2 0.00% loss, 43.55 ms latency, 0.50 ms jitter | PASS |
| VLAN10_Rule (VLAN 10) | WAN1 – Internet (port1) | Internet (port1) | PASS |
| VLAN20-Rule (VLAN 20) | WAN2 – NAT (port2) | NAT (port2) | PASS |
| VLAN30-Rule (VLAN 30) | WAN1 + WAN2, round-robin load balance | Internet (port1) and NAT (port2) | PASS |

Observed egress was read from FortiView Sessions. The screenshots behind each row are in [Screenshots & Evidence](#screenshots--evidence), and the failover and recovery tests are described under [Testing & Verification](#testing--verification).

## Network Architecture

The network consists of:

- FortiGate Firewall (FortiGate VM)
- Two WAN connections (Internet and NAT)
- Internal Layer 2 switching
- Three segmented VLANs
- EVE-NG virtual lab environment

## Network Topology

![SD-WAN Network Topology](01-Network-Topology.png)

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
- Failure Threshold: 5 · Recovery Threshold: 5

Measured with both links up: WAN1 (port1) 0.00% packet loss, 43.44 ms latency, 0.45 ms jitter; WAN2 (port2) 0.00% packet loss, 43.55 ms latency, 0.50 ms jitter. The latency graph for the test window is in the screenshot below; it shows one brief spike above the 100 ms SLA line while packet loss stayed at 0.00%.

![Health Check and Performance SLA](07-Health-Check-SLA.png)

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

## Opening the Lab

The lab is an EVE-NG topology, so it needs an EVE-NG installation with the right node images before the `.unl` file will open cleanly.

**EVE-NG.** The lab file does not pin an EVE-NG version; any current EVE-NG release (Community or Pro) with the templates below installed will open it. FortiOS in the lab is 7.0.5.

**Node images required:**

| Node | Template | Image |
|---|---|---|
| FG (FortiGate) | `fortinet` | `fortinet-FGT-v7.0.5` (FortiGate VM64-KVM, FortiOS 7.0.5) |
| Switch, SW (Layer 2) | `viosl2`, `iol` | `viosl2-adventerprisek9-m.cml.SSA.high_iron_20180510`, `i86bi-linux-l2-adventerprisek9-15.2d.bin` |
| VPC1–VPC3 | `vpcs` | built into EVE-NG, no image needed |

**Import.** Unzip `SD-WAN.zip`, then import `SD-WAN.unl` into EVE-NG (use Import from the lab list in the web UI, or copy the `.unl` into `/opt/unetlab/labs/` on the EVE-NG host and reload the page).

**Re-point the WAN clouds.** The two WAN sides are EVE-NG host network clouds: `pnet1` ("internet") for FortiGate port1 and `pnet0` ("NAT") for port2. Those clouds map to network interfaces on the machine running EVE-NG, so on another machine they will not exist as-is. Point each cloud at an interface on your own host, then set the FortiGate port1/port2 addresses and default gateways to match that subnet. In this lab they were `192.168.1.99/24` via `192.168.1.1` and `192.168.2.131/24` via `192.168.2.2`.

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

### Health Check & Performance SLA
![Health Check SLA](07-Health-Check-SLA.png)

### VLAN 10 – WAN1 Priority
![VLAN 10 WAN1](02-VLAN10-WAN1.png)

### VLAN 20 – WAN2 Priority
![VLAN 20 WAN2](03-VLAN20-WAN2.png)

### VLAN 30 – Load Balancing
![VLAN 30 Load Balancing](04-VLAN30-Load-Balancing.png)

### WAN Failover
![WAN Failover](05-WAN-Failover.png)

### WAN Recovery
![WAN Recovery](06-WAN-Recovery.png)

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

- `SD-WAN.zip` – the EVE-NG lab file (`.unl`) for the topology.
- `configs/FortiGate-SD-WAN.conf` – the FortiGate configuration export for this lab. It is a sanitised copy: admin and user password hashes, certificates and SSH host keys are redacted (each removed value is marked `REDACTED`). Interfaces, VLANs, SD-WAN settings, health check, rules, firewall policies, NAT and static routes are unchanged.

## Security Notice

This repository is intended for educational and lab demonstration purposes. The published FortiGate configuration contains no passwords, private keys or certificates.

## Project Status

Core SD-WAN configuration and traffic-steering tests completed successfully.

WAN failure detection, failover to the secondary link, link recovery, and VLAN-based traffic steering were verified in the lab.

## License

Released under the MIT License. See [LICENSE](LICENSE).

---

**Islam Mahmoud Wahba Shalaby** – [LinkedIn](https://www.linkedin.com/in/islam-wahba-shalaby)
