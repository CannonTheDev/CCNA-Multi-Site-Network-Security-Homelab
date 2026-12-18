# CCNA Lab 2 · Multi-Site Enterprise Network Security

[Download the Packet Tracer checkpoint](./CCNA-Lab-02-Multi-Site-Enterprise-Network.pkt) · [Lab 1 — VLANs and access control](https://github.com/undefined)

Can Dallas still reach Houston through Austin if the direct WAN link fails? I’m building a three-site network in Cisco Packet Tracer 9.0.1 to test that question and check whether guest isolation holds after routing changes.

**December 17, 2026 · Device placement verified.** The initial screenshot shows four Cisco 2911 routers and six Catalyst 2960-24TT switches with the display names below. No cables are visible. The saved project is an early checkpoint. Connectivity tests are pending.

## Planned topology

```mermaid
flowchart TD
  ISP[ISP-R1] ---|NAT/PAT at Houston| H[HOU-R1]
  H --- D[DAL-R1]
  H --- A[AUS-R1]
  D --- A
  D --- DS[DAL-SW1] === DS2[DAL-SW2]
  H --- HS[HOU-SW1] === HS2[HOU-SW2]
  A --- AS[AUS-SW1] === AS2[AUS-SW2]
```

Each switch pair will use EtherChannel. The WAN triangle provides an alternate path for a single link failure. Houston remains the only internet exit.

| Site | Reserved block | Purpose |
|---|---|---|
| Houston | 10.10.0.0/16 | Headquarters and shared services |
| Dallas | 10.20.0.0/16 | Branch users |
| Austin | 10.30.0.0/16 | Branch users |
| WAN | 10.255.0.0/24 | Point-to-point links |
| ISP | 203.0.113.0/24 | Simulated external network |

## Build tracker

- [x] Place and label all ten devices
- [ ] Install one HWIC-2T in each site router and verify two serial interfaces per router
- [ ] Cable the WAN and LAN links and record interface assignments
- [ ] Size VLAN subnets with VLSM and configure SSH management
- [ ] Configure VLANs, trunks, EtherChannel, spanning tree and inter-VLAN routing
- [ ] Verify DHCP leases and DNS resolution at each site
- [ ] Establish OSPF neighbors and configure NAT overload at Houston
- [ ] Test ACLs, guest isolation and switch port security
- [ ] Run failure and recovery tests and record results

## Validation plan

| Test | Expected result | Evidence to capture |
|---|---|---|
| Houston–Dallas link down | Dallas reaches Houston through Austin after convergence | Before and after traceroutes, OSPF neighbors and lost pings |
| One EtherChannel member down | The remaining member carries traffic | `show etherchannel summary` and cross-switch pings |
| Guest attempts management access | Guest fails while authorized IT succeeds, including during failover | SSH results and ACL counter changes |
| Branch traffic exits Houston | A client reaches the simulated external host | Client test and `show ip nat translations` |
