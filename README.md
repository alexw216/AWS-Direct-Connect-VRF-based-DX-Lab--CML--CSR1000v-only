# AWS Direct Connect – VRF-based DX Lab (CML, CSR1000v-only)

This lab simulates an AWS Direct Connect deployment using only the built-in CSR1000v image in Cisco Modeling Labs (CML), without MACsec. It models:

- Customer router (CSR1-CUSTOMER, AS 65010)
- AWS Edge router (CSR2-AWS-EDGE, AS 64512)
- AWS Core router (CSR3-AWS-CORE, AS 64520)
- Four VRFs: DX-PUBLIC, DX-PRIVATE-A/B/C
- Per-VRF VLANs and eBGP sessions on both customer–edge and edge–core links

## Topology

- CSR1 ↔ CSR2: GigabitEthernet1, subinterfaces 101–104 (per VRF)
- CSR2 ↔ CSR3: GigabitEthernet2 ↔ GigabitEthernet1, subinterfaces 101–104 (per VRF)
- Loopbacks on customer and core represent customer prefixes and AWS services.

## Files

- `AWS-DX-No-MacSec.yaml` – CML topology
- `configs/CSR1-CUSTOMER.cfg` – Customer router config
- `configs/CSR2-AWS-EDGE.cfg` – AWS Edge config
- `configs/CSR3-AWS-CORE.cfg` – AWS Core config

## Usage

1. Import `AWS-DX-No-MacSec.yaml` into CML.
2. Start all nodes.
3. Paste the corresponding config file into each router (CSR1/2/3).
4. Save configs if desired (`write memory`).

## Verification Steps

### 1. Interface and VLAN status

On each router:

```bash
show ip interface brief
show interfaces gigabitEthernet1.101
show interfaces gigabitEthernet1.102
show interfaces gigabitEthernet1.103
show interfaces gigabitEthernet1.104

On CSR2:
show interfaces gigabitEthernet2.101
show interfaces gigabitEthernet2.102
show interfaces gigabitEthernet2.103
show interfaces gigabitEthernet2.104

All subinterfaces should be up/up.

2. VRF routing
On CSR1:

show ip route vrf DX-PUBLIC
show ip route vrf DX-PRIVATE-A
show ip route vrf DX-PRIVATE-B
show ip route vrf DX-PRIVATE-C


On CSR3:

show ip route vrf DX-PUBLIC
show ip route vrf DX-PRIVATE-A
show ip route vrf DX-PRIVATE-B
show ip route vrf DX-PRIVATE-C


You should see connected /30s and loopback /32s in each VRF.

3. BGP session status
The CML CSR1000v image uses classic VPNv4 syntax.

On each router:
show ip bgp vpnv4 vrf DX-PUBLIC summary
show ip bgp vpnv4 vrf DX-PRIVATE-A summary
show ip bgp vpnv4 vrf DX-PRIVATE-B summary
show ip bgp vpnv4 vrf DX-PRIVATE-C summary


All neighbors should be in Established state with prefixes received.

4. End-to-end reachability
From CSR1:

ping vrf DX-PUBLIC 192.0.2.200
ping vrf DX-PRIVATE-A 198.51.100.200
ping vrf DX-PRIVATE-B 203.0.113.200
ping vrf DX-PRIVATE-C 10.200.200.200


From CSR3:

ping vrf DX-PUBLIC 192.0.2.10
ping vrf DX-PRIVATE-A 198.51.100.10
ping vrf DX-PRIVATE-B 203.0.113.10
ping vrf DX-PRIVATE-C 10.10.10.10


All pings should succeed.

Notes
This lab intentionally omits MACsec due to licensing constraints on CSR1000v/C8000v images.

The design is structured to be easily extended with:

Route policies (prefix-lists, communities)

Dual-edge HA (second AWS Edge router)

IPSec overlays if encryption is desired.


