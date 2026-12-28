# Addressing and wiring

[Project overview](../README.md) · [Packet Tracer topology](topology.png) · [Validation](validation.md)

## Venue

SW1 is a 2960-24TT. Its Fa0/16 trunk connects to EDGE G0/0 and carries VLANs 10, 20, 30 and 40. Each tagged subinterface on EDGE is the default gateway for one VLAN. Fa0/1–5 are access ports with PortFast. Unused switch ports are shut down.

| VLAN | Role and SW1 ports | Subnet | Gateway | Address assignment | Planned / usable leases |
| --- | --- | --- | --- | --- | --- |
| 10 | Attendee A and B · Fa0/1–2 | 10.20.0.0/25 | 10.20.0.1 | 10.20.0.10–126 | 100 / 117 |
| 20 | Exhibitor · Fa0/3 | 10.20.0.128/26 | 10.20.0.129 | 10.20.0.140–190 | 40 / 51 |
| 30 | Staff · Fa0/4 | 10.20.0.192/27 | 10.20.0.193 | 10.20.0.200–222 | 20 / 23 |
| 40 | Schedule server · Fa0/5 | 10.20.0.224/28 | 10.20.0.225 | Static 10.20.0.226 | No pool |

The three [HQ exclusions](../configs/HQ.txt) reserve .1–.9, .129–.139 and .193–.199. This leaves **191 assignable client addresses** and 31 spare addresses across the three separate pools. Spare addresses in one VLAN cannot be lent automatically to another. The block 10.20.0.240/28 remains unallocated.

The [pool display](HQ-verification.txt) reports “Excluded addresses” as 3 in each pool. The capacity calculation above uses the actual start and end addresses in the configuration. For example, the attendee /25 has 126 usable hosts, nine reserved addresses and 117 possible leases.

## Routed links

All three routers are Cisco 2911s. Each row represents one physical connection outside the venue switch.

| Link | Network | First endpoint | Second endpoint |
| --- | --- | --- | --- |
| Private transit | 10.255.0.0/30 | EDGE G0/2 · 10.255.0.1 | HQ G0/0 · 10.255.0.2 |
| Check-in | 10.50.0.0/24 | HQ G0/1 · 10.50.0.1 | Private HTTP · 10.50.0.10 |
| WAN | 203.0.113.0/30 | EDGE G0/1 · 203.0.113.2 | ISP G0/0 · 203.0.113.1 |
| Public services | 198.51.100.0/25 | ISP G0/1 · 198.51.100.1 | DNS and HTTP · 198.51.100.10 |
| Visitor | 198.51.100.128/25 | ISP G0/2 · 198.51.100.129 | Offsite PC · 198.51.100.130 |

Each directly attached endpoint uses the router address on its own link as its gateway. The venue DHCP pools and offsite visitor use 198.51.100.10 for DNS.

## Packet paths

**Private routing.** EDGE routes 10.50.0.0/24 via 10.255.0.2. HQ routes 10.20.0.0/24 back via 10.255.0.1. The private transit interface has no NAT role, so the staff request keeps its original source address. EDGE sends other unmatched destinations to 203.0.113.1.

**Client addressing.** On G0/0.10, .20 and .30, `ip helper-address 10.255.0.2` forwards requests to HQ. The relay's client-facing interface address identifies the subnet. HQ supplies the matching gateway and DNS options.

**Outbound web.** `web.test` resolves to 198.51.100.10. Standard ACL 1 selects the client subnets for overload on EDGE G0/1. Outside replies return to 203.0.113.2. The translation entries identify the inside clients.

**Published schedule.** `schedule.test` resolves to 203.0.113.2. EDGE translates TCP destination port 80 to 10.20.0.226 port 80. Responses from the server use the same mapping in reverse. Use the offsite PC for this test. Internal access via the public address was outside the test scope.

## Policy boundaries

- ACLs 101 and 102 apply inbound on the attendee and exhibitor subinterfaces. They allow DHCP broadcasts and specific DHCP renewals to HQ before denying routed traffic to 10.0.0.0/8. Each then permits the correct guest source subnet toward remaining destinations.
- This covers more than check-in. It also blocks routed guest traffic to other 10/8 networks, including the schedule server's private IP. Two attendees in the same VLAN can still communicate through SW1 without crossing EDGE.
- ACL 104 applies inbound on the schedule VLAN. It denies traffic toward 10/8, then permits TCP from 10.20.0.226 with source port 80. That is a stateless source-port rule. It does not track established connections.
- The simulated ISP has only its directly connected networks. The public ranges and `.test` hostnames are local to this exercise. The HTTP pages are static demonstrations with no real registration data.

## Reading the configuration snapshots

The files under [configs](../configs/) show the IOS settings captured from the lab. To reconstruct the design manually, create VLANs 10, 20, 30 and 40 on SW1, configure the documented ports, enable the connected router interfaces and reproduce the endpoint services. The switch's VLAN database and the Packet Tracer server content travel with the [project file](../Conference-Network.pkt).
