# High Availability Network

This project is the fourth part of my network portfolio.
It adds redundancy to the network from [Project 3 – Network Security Hardening](https://github.com/Urbain-Temezeu/network-security-hardening).

The goal: the network must keep working if a cable, a switch or a router fails.

## Topology

![Topology](screenshots/01-topology.png)

![HQ detail](screenshots/01b-topology-hq.png)

Changes in this project:
- 3 cables between S1 and S2, grouped in one EtherChannel (Fa0/5–7)
- New router **R5** at HQ, connected to S2 and to R3 (10.0.0.12/30)
- R1 and R5 share a virtual gateway with HSRP

## High Availability Features

| # | Feature | Devices | Protection |
|---|---------|---------|------------|
| 1 | EtherChannel (LACP) | S1, S2 | One cable can fail without losing the link |
| 2 | Rapid PVST+ | All switches | Fast convergence, S1 is the root bridge |
| 3 | PortFast + BPDU Guard | S1, S2 | PC ports start fast, no switch allowed |
| 4 | HSRP | R1, R5 | The gateway keeps working if R1 fails |
| 5 | CDP / LLDP | All devices | Neighbor discovery |

## HSRP Addressing

| VLAN | R1 (Active) | R5 (Standby) | Virtual IP (gateway) |
|------|-------------|--------------|----------------------|
| 10 | 192.168.10.2 | 192.168.10.3 | 192.168.10.1 |
| 20 | 192.168.20.2 | 192.168.20.3 | 192.168.20.1 |
| 30 | 192.168.30.2 | 192.168.30.3 | 192.168.30.1 |
| 99 | 192.168.99.252 | 192.168.99.253 | 192.168.99.1 |

The PCs still use .1 as gateway: nothing changes for them.
In VLAN 99, .2 and .3 are already used by S1 and S2, so the routers use .252 and .253.

## Configuration and Tests

### 1. EtherChannel (LACP)
Fa0/5, Fa0/6 and Fa0/7 between S1 and S2 are grouped in Port-channel 1.
S2 is in LACP **active** mode and S1 in **passive** mode (passive + passive = no channel).
The trunk is configured on Port-channel 1 (native VLAN 1000, VLANs 10, 20, 30, 99).

![S1 EtherChannel](screenshots/02-s1-etherchannel-summary.png)
![S2 EtherChannel](screenshots/03-s2-etherchannel-summary.png)

Po1(SU): Layer 2 and in use. All ports are (P): in the port-channel.

**Troubleshooting – DHCP snooping**
After the EtherChannel, the PCs on S2 did not get an IP address.
DHCP replies from R1 arrive on S2 through Po1, but Po1 was not trusted.

![Po1 untrusted](screenshots/04-dhcp-snooping-po1-untrusted.png)

> **Packet Tracer limitation:** the Port-channel interface does not support
> `ip dhcp snooping trust`. DHCP snooping is disabled on S2 in this lab.
> On a real Cisco switch, the fix is: `interface Port-channel1` → `ip dhcp snooping trust`.

![DHCP OK](screenshots/05-dhcp-ok-after-fix.png)

**Failover test**
A continuous ping (`ping -t`) runs between two PCs, and Fa0/5 is shut down.

![Link down](screenshots/06-etherchannel-link-down.png)
![No loss](screenshots/07-etherchannel-ping-no-loss.png)
![One port down](screenshots/08-etherchannel-summary-one-port-down.png)

0% loss: the traffic uses the 2 other cables. Fa0/5 is (D) and Po1 stays (SU).

### 2. Rapid PVST+
All switches use Rapid PVST+ (faster convergence than classic STP).
S1 is the root bridge (`root primary`) and S2 is the backup root (`root secondary`)
for VLANs 10, 20, 30 and 99.

![Root VLAN 10 and 20](screenshots/09-stp-root-vlan10-20.png)
![Root VLAN 30 and 99](screenshots/10-stp-root-vlan30-99.png)

- "This bridge is the root" on S1 for all VLANs
- Priority 4106 = 4096 (priority) + 10 (VLAN number, sys-id-ext)
- Po1 has a cost of 9 (one FastEthernet link = 19): STP sees the EtherChannel as one faster link

On S2, Po1 is the root port (best path to the root bridge).
S2 has priority 28672: if S1 fails, S2 becomes the root.

![S2 root port](screenshots/11-stp-s2-root-port.png)

> `root primary` calculates the priority only once. A fixed value
> (`spanning-tree vlan X priority 4096`) gives more control.

**PortFast and BPDU Guard**
On the PC ports, PortFast makes the port go to forwarding immediately.
BPDU Guard shuts down the port if a switch is connected (protection against loops).

### 3. HSRP
R1 and R5 share a virtual gateway (.1) in each VLAN.
R1 has priority 110 and preempt: it is the Active router.
R5 has priority 100 (default): it is the Standby router.
The HSRP group number is the same as the VLAN number.

![R1 standby](screenshots/12-hsrp-r1-standby-brief.png)
![R5 standby](screenshots/13-hsrp-r5-standby-brief.png)

R5 has the same configuration as R1 on the LAN side: same VLANs,
same ACL on VLAN 20, and OSPF for all HQ networks.
So the network is secure and reachable when R5 is Active.

**Failover test**
A continuous ping runs from PC-admin_1 to a PC in Branch 1. Then R1 G0/1 is shut down.

![R1 down](screenshots/15-hsrp-r1-down-topology.png)
![Failover ping](screenshots/14-hsrp-failover-ping.png)

- 3 timeouts: R5 becomes Active (about 10 seconds)
- Then the replies come back: the PCs still use .1 as gateway
- TTL changes from 126 to 125: the path changes
  - Before: PC → R1 → R2 → PC
  - After: PC → R5 → R3 → R2 → PC

![R5 active](screenshots/16-hsrp-r5-active.png)

**Preempt test**
R1 G0/1 is turned on again. With preempt and a higher priority, R1 becomes Active again.

![Preempt](screenshots/17-hsrp-preempt-r1-active.png)

> **Limitation:** the DHCP server is only on R1. If R1 fails, the PCs keep
> their IP address, but a new PC cannot get one.

### 4. CDP and LLDP

CDP shows the directly connected neighbors: name, local port, remote port and model.

![CDP](screenshots/18-cdp-neighbors-s1.png)

LLDP is disabled by default on Cisco. It is enabled with `lldp run` on all devices.

![LLDP](screenshots/19-lldp-neighbors-s1.png)

| | CDP | LLDP |
|---|---|---|
| Standard | Cisco proprietary | IEEE 802.1AB (all vendors) |
| Default on Cisco | Enabled | Disabled |

> **Security note:** CDP and LLDP give information to anyone connected.
> In a company, they are disabled on PC ports (`no cdp enable`).

## Skills Demonstrated

- EtherChannel with LACP (active/passive)
- Rapid PVST+, root bridge election and STP cost
- PortFast and BPDU Guard
- HSRP: virtual IP, priority, preempt and failover
- CDP and LLDP
- Troubleshooting (DHCP snooping on Port-channel)
- Redundancy tests with continuous ping and TTL analysis

## Future Improvements

- DHCP redundancy (second DHCP server on R5)
- HSRP interface tracking (R1 gives the Active role if its WAN link fails)
- Disable CDP/LLDP on PC ports
- Project 5: NTP, Syslog, SNMP and QoS

## Previous Projects

1. [Small Business Network](https://github.com/Urbain-Temezeu/small-business-network)
2. [Multi-Site OSPF Network](https://github.com/Urbain-Temezeu/multi-site-ospf-network)
3. [Network Security Hardening](https://github.com/Urbain-Temezeu/network-security-hardening)

## Author

**[Urbain Temezeu]**
Network Technician | Cisco NetAcad Network Technician Career Path | Preparing CCNA
[LinkedIn](https://linkedin.com/in/ton-lien)