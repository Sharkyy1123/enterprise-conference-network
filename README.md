# Enterprise Conference Network

Three client VLANs share one public IPv4 address in this Cisco Packet Tracer lab. The address plan covers 100 attendees, 40 exhibitors and 20 staff.

![Network topology showing the venue, headquarters and simulated ISP](docs/network.png)

## Verified results

| Feature | What the tests showed |
| --- | --- |
| [DHCP relay](docs/validation.md#dhcp-relay) | HQ issued four leases across three VLANs. The packet trace shows how the relay identified the exhibitor subnet. |
| [NAT overload](docs/EDGE-verification.txt) | Three clients used TCP source port `1026` at once. EDGE mapped them to ports `1024`, `1025` and `1026` on one public IP. |
| [Static PAT](docs/schedule-reopened.jpg) | An offsite visitor loaded `schedule.test` through port `80` on the same public IP. |
| [Access control](docs/validation.md#access-control) | All three groups reached the public website. Only staff could access the private check-in page. |

## Run the lab

Open [Conference-Network.pkt](Conference-Network.pkt) in Cisco Packet Tracer 9.0.1. For a guided walkthrough, download and extract the repository, then open [Review.html](Review.html) locally.

[Network design](docs/design.md) · [Device configurations](configs/) · [Test results and troubleshooting](docs/validation.md)
