# Cisco SOHO Network Lab (Packet Tracer)

Built a small office/home office (SOHO) network in Cisco Packet Tracer: separate VLANs for staff, guests, and management, DHCP and NAT on the router, SSH-only remote administration, and an access list that keeps the guest network away from internal devices.

**Completed:** December 2026

## Objective
Design and configure a small business network from scratch and confirm each piece works:
- Segment the network into VLANs and trunk them to a router (router-on-a-stick)
- Hand out addresses with DHCP and give the LAN internet access through NAT
- Secure the router with an enable secret, a local user, and SSH-only access
- Isolate the guest VLAN from staff and management networks with an ACL
- Document the problems hit along the way and how they were fixed

## Environment

| Component | Details |
|---|---|
| Simulator | Cisco Packet Tracer 9.0.1 |
| Office router | Cisco 1941, hostname `SOHO-R1` |
| ISP router | Cisco 1941, hostname `ISP` (stands in for the internet provider) |
| Switch | Cisco 2960-24TT, hostname `SOHO-SW1` |
| End devices | `PC-Staff1`, `PC-Staff2`, `PC-Guest1`, and a `Web-Server` on the "internet" side |

![Network topology](screenshots/01-topology.png)
*Topology with the port labels showing every connection.*

## IP Plan

| Network | VLAN | Subnet | Gateway |
|---|---|---|---|
| Staff | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Guest | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Management | 99 | 192.168.99.0/24 | 192.168.99.1 |
| SOHO-R1 to ISP | | 203.0.113.0/30 | ISP .1, SOHO-R1 .2 |
| ISP to Web-Server | | 198.51.100.0/24 | ISP .1, Web-Server .10 |

| Switch port | Connects to | VLAN |
|---|---|---|
| Fa0/1, Fa0/2 | Staff PCs | 10 (STAFF) |
| Fa0/3 | PC-Guest1 | 20 (GUEST) |
| Fa0/24 | SOHO-R1 Gi0/0 | Trunk (10, 20, 99) |
| Fa0/4 to Fa0/23, Gi0/1, Gi0/2 | Unused | 999 (PARKING), shut down |

## Steps Performed

**1. Built the topology** with an office router, a switch, three PCs, an ISP router, and a web server. Straight-through cables connect the router to the switch and the switch to the PCs, and cross-over cables connect the router to the ISP router and the ISP router to the server.

![Topology](screenshots/01-topology.png)

**2. Configured the switch.** Created VLANs 10 (STAFF), 20 (GUEST), 99 (MGMT), and 999 (PARKING), assigned the access ports, set Fa0/24 as an 802.1Q trunk allowing VLANs 10, 20, and 99, gave the switch a management address on VLAN 99, and shut down every unused port in the parking VLAN.

![VLAN brief](screenshots/02-vlan-brief.png)

**3. Brought up the trunk** once the router side was configured. The switch shows Fa0/24 trunking with all three VLANs active.

![Trunk](screenshots/03-trunk.png)

**4. Configured the router with subinterfaces** (router-on-a-stick), one per VLAN, plus the link to the ISP and a default route.

![Router interfaces](screenshots/04-router-interfaces.png)

**5. Set up DHCP** on the router with a pool for Staff and a pool for Guest, excluding the first ten addresses of each network for fixed devices. The PCs picked up addresses in their own VLAN's subnet.

![Staff PC DHCP](screenshots/05-pc-dhcp.png)
![Guest PC DHCP](screenshots/05a-pc-dhcp-guest.png)
![DHCP bindings](screenshots/06-dhcp-bindings.png)

**6. Configured NAT overload (PAT)** so Staff and Guest devices share the router's outside address when they reach the ISP side, and tested with a ping to the web server.

![Ping to server](screenshots/07-ping-outside.png)
![NAT translations](screenshots/08-nat-translations.png)

**7. Secured the router.** Set an enable secret, encrypted passwords in the config, added a login banner, created a local admin user, generated a 2048-bit RSA key, and limited remote access to SSH version 2. Verified by connecting over SSH from a Staff PC to the management address.

![SSH login](screenshots/09-ssh-login.png)

**8. Isolated the guest network with an extended ACL** applied inbound on the Guest subinterface. It blocks Guest from the Staff and Management networks but still allows internet access. Verified with pings from the Guest PC and the ACL's match counters.

![Guest isolation](screenshots/10-guest-isolation.png)
![ACL matches](screenshots/11-acl-matches.png)

## Configuration Files
- [SOHO-R1 running config](configs/SOHO-R1.txt)
- [SOHO-SW1 running config](configs/SOHO-SW1.txt)
- [ISP running config](configs/ISP.txt)
- [Packet Tracer project file](soho-lab.pkt)

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| A PC showed a `169.254.x.x` address instead of a DHCP lease | The DHCP pools had not been configured on SOHO-R1 yet, so no server answered | Created the STAFF and GUEST pools, then switched the PC from Static back to DHCP to request a new lease |
| `show interfaces trunk` printed nothing on the switch | The router side of the link was still down, so the trunk could not come up | Confirmed the trunk settings with `show interfaces fa0/24 switchport`, then re-ran the command after configuring SOHO-R1 |
| `show running-config interface ...` was rejected on the switch | The switch's CLI does not accept that form of the command, and the session was also in user mode | Used `show interfaces fa0/24 switchport` instead and ran `enable` first |
| Pasted configuration lines returned `% Invalid input detected` | The session was in user or privileged mode, so global configuration commands were rejected | Ran `enable` and `configure terminal` first, and pasted configuration one block at a time |
| A mistyped command caused a long "Translating..." delay | The router treated the typo as a hostname and tried a DNS lookup | Turned off name lookup with `no ip domain-lookup` |
| Part of the SSH configuration errored mid-paste | The router printed an SSH-enabled log message while the paste was still running | Re-entered the remaining lines after the message finished |
| First SSH login attempt failed with a timeout | The password was not entered before the login timer expired | Reconnected and entered the password promptly |
| `show access-lists` showed no match counts | No Guest traffic had hit the ACL yet | Pinged a Staff address from the Guest PC, then re-ran the command |

![PC with a 169.254 address](screenshots/ts-01-apipa-address.png)
*The failed DHCP request from the first troubleshooting row.*

## Skills Demonstrated
- VLAN design and 802.1Q trunking
- Inter-VLAN routing with router subinterfaces
- IP addressing and subnet planning
- DHCP server configuration, including excluded ranges
- NAT overload (PAT) configuration
- Device hardening: enable secret, local accounts, banner, SSH-only access, and shutting down unused ports
- Extended ACLs for network segmentation
- Verifying a build with `show` commands, `ping`, and SSH
- Systematic troubleshooting and documentation

## Lessons Learned
- A trunk only shows up in `show interfaces trunk` once both ends of the link are working, so configure the router before judging the switch.
- ACL match counters stay empty until traffic actually hits the rule, so generate the traffic before checking.
- A `169.254.x.x` address on a PC usually means DHCP never answered, so check the server side first.
- Paste configuration in small blocks and check the prompt mode between them.

## Next Steps
- Add port security on the access ports
- Add a second access list that restricts which devices can reach the management network
- Add a wireless access point for the guest network
- Back up and restore the router configuration to a TFTP server
