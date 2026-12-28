# Validation and troubleshooting

[Project overview](../README.md) · [Address plan](design.md) · [Open lab](../Conference-Network.pkt)

Tested in Cisco Packet Tracer 9.0.1. The original router captures preserve the simultaneous translations, DHCP bindings and ACL counters. The VLAN 20 packet trace and the web tests below were collected with the saved project reopened. Dynamic ports, counters, lease order and elapsed simulation times can vary.

## DHCP relay

**Question** — How does a DHCP server at HQ choose an address for a client behind EDGE?

The VLAN 20 client has hardware address `0001.63A0.ADA2`. Follow that identifier from the relayed packet to the [HQ bindings](HQ-verification.txt). The relay field identifies the requesting subnet, while the hardware address identifies this client.

| Simulation time | Observation | Packet Tracer evidence |
| --- | --- | --- |
| 0.000 s | The client sends Discover from 0.0.0.0 to 255.255.255.255, UDP 68 → 67. | [Discover](dhcp-discover.jpg) |
| 0.004 s | HQ sees a unicast to 10.255.0.2. The DHCP relay address is 10.20.0.129, inside the exhibitor /26. | [IP header](relay-hq.jpg) · [Relay agent address](dhcp-giaddr.jpg) |
| 1.513 s | The PC processes an Offer and sends a broadcast Request in the same client event. | [Inbound Offer](dhcp-offer.jpg) · [Outbound Request](dhcp-request.jpg) |
| 1.516 s | The request reaches HQ through SW1 and EDGE. | [Event list](dhcp-events.csv) |
| 1.519 s | The client processes the ACK and installs its IP configuration. | [ACK](dhcp-ack.jpg) · [Resulting configuration](dhcp-exhibitor.jpg) |

**Result** — 10.20.0.140, mask 255.255.255.192, gateway 10.20.0.129, DNS 198.51.100.10. The [staff PC](dhcp-staff.jpg) receives 10.20.0.200/27 with gateway 10.20.0.193 and the same DNS server. HQ lists two attendee leases and one each for exhibitors and staff.

**Replay** — In a working copy, let the switch finish starting in Realtime. Switch to Simulation, use Show All/None and Edit Filters to leave DHCP visible, then go to Exhibitor → Desktop → IP Configuration. Select Static once and switch back to DHCP. Step forward through the exchange. A release from the old lease can precede Discover. Inspect the packet arriving at HQ under Inbound PDU Details → DHCP → Relay Agent Address. At the PC, select Layer 7 on each side of the Offer event. Return to Realtime after the ACK.

On HQ, enter `enable` from the user prompt and run the following commands.

```text
show ip dhcp binding
show ip dhcp pool
show ip route
```

[HQ console capture](hq.jpg) · [Bindings and pools as text](HQ-verification.txt)

## Outbound PAT and DNS

Open `http://web.test` in quick succession from Attendee B, Exhibitor and Staff. On EDGE, use `enable` and inspect the table immediately.

```text
show ip nat translations
show ip nat statistics
show access-lists
```

In the [captured output](EDGE-verification.txt), the DNS rows target UDP 53 and the web rows target TCP 80 at 198.51.100.10. Three different private addresses used TCP source port 1026. EDGE translated them to 203.0.113.2 ports 1024, 1025 and 1026. The snapshot contains 11 entries, including one static entry. Dynamic entries age out. Generate traffic before comparing a new run.

**Protocol walkthrough** — For a separate TCP walkthrough, filter DNS, TCP and HTTP in Simulation and use a client with an uncached name. Look for the DNS answer, TCP SYN, SYN-ACK and ACK, then HTTP GET and the reply. The evidence here records DNS and TCP translations and rendered pages. A TCP handshake trace is a suggested follow-up exercise.

## Access control

Each PC used the identical private URL. The two restricted clients then opened the same public site. This controls for a broken client or missing gateway. Staff success independently checks that the private server is online.

| Origin | Private check-in · `http://10.50.0.10` | Public web · `http://web.test` |
| --- | --- | --- |
| Attendee B · VLAN 10 | [Request Timeout](attendee-denied.jpg) | [External connectivity test](attendee-web.jpg) |
| Exhibitor · VLAN 20 | [Request Timeout](exhibitor-denied.jpg) | [External connectivity test](exhibitor-web.jpg) |
| Staff · VLAN 30 | [Staff check-in desk](staff-checkin.jpg) | [TCP translation from 10.20.0.200](EDGE-verification.txt) |

The [EDGE console](edge.jpg) shows 12 matches on each guest deny rule in the original run. A match counts a packet. A single browser request may generate several packets and retransmissions. For a fresh comparison, read `show access-lists` before and after one request. Check ACL 101 for attendees and ACL 102 for exhibitors. ACL 1 only selects sources for NAT overload.

## Inbound static PAT

From **Offsite visitor**, open `http://schedule.test`. The [rendered schedule](schedule-reopened.jpg) shows a 09:00 keynote. DNS points to 203.0.113.2. The [EDGE translation table](EDGE-verification.txt) shows the permanent TCP mapping to 10.20.0.226:80 and connections from 198.51.100.130. The visitor uses a separate ISP subnet. The private schedule address never needs to appear in public DNS.

## Optional fault exercises

These are reproducible drills for a disposable copy. The supplied project retains the working configuration. Establish a passing baseline first, run one drill at a time and avoid saving the fault into the baseline.

### Attendees lose DHCP

On EDGE, temporarily remove the helper from the attendee subinterface.

```text
configure terminal
interface GigabitEthernet0/0.10
 no ip helper-address 10.255.0.2
end
```

Request a fresh lease on Attendee A by toggling Static and DHCP. An existing lease can mask the fault. Compare with Exhibitor. Check for a Discover at EDGE and no corresponding relayed Discover at HQ. Restore the helper, request DHCP again and check for a lease from .10 through .126.

```text
configure terminal
interface GigabitEthernet0/0.10
 ip helper-address 10.255.0.2
end
```

### Exhibitors get a lease but cannot browse

On EDGE, temporarily remove the inside NAT role from VLAN 20.

```text
configure terminal
interface GigabitEthernet0/0.20
 no ip nat inside
end
```

Keep the lease and try `http://198.51.100.10` from Exhibitor and Attendee B. Using the IP isolates this test from DNS. Check for a new exhibitor entry on EDGE. Without translation, the ISP has no route back to 10.20.0.140. Restore the role and test both the IP and `web.test`.

```text
configure terminal
interface GigabitEthernet0/0.20
 ip nat inside
end
```
