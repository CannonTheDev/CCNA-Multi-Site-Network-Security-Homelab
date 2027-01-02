# CCNA Lab 2 · Multi-Site Enterprise Network Security

[Download the Packet Tracer checkpoint](./CCNA-Lab-02-Multi-Site-Enterprise-Network.pkt) · [Lab 1 — VLANs and access control](https://github.com/CannonTheDev/CCNA-Enterprise-Network-Homelab)

Can Dallas still reach Houston through Austin if the direct WAN link fails? I’m building a three-site network in Cisco Packet Tracer 9.0.1 to test that question and check whether guest isolation holds after routing changes.

**December 17, 2026 · Physical layout verified.** The latest screenshot shows four Cisco 2911 routers, six Catalyst 2960-24TT switches and all 13 planned links. The downloadable project is an earlier device-placement checkpoint. Connectivity tests are pending.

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
- [x] Confirm the HWIC-2T in HOU-R1 slot eHWIC 0 by visual inspection of the Packet Tracer Physical tab (December 17, 2026)
- [x] Verify HOU-R1 with `show ip interface brief`. Both `Serial0/0/0` and `Serial0/0/1` appeared with unassigned addresses, administratively down and protocol down before cabling.
- [x] Verify DAL-R1 with `show ip interface brief`. IOS detected `Serial0/0/0` and `Serial0/0/1`. Both were unassigned and administratively down with protocol down before cabling.
- [x] Verify AUS-R1 with `show ip interface brief`. IOS detected `Serial0/0/0` and `Serial0/0/1` in slot 0. Both were unassigned and administratively down with protocol down.
- [x] Confirm the Houston–Dallas, Houston–Austin and Dallas–Austin serial cables in the topology screenshot. All three links showed red status indicators.
- [x] Confirm three router-to-SW1 links, the Houston-to-ISP link and two SW1-to-SW2 cables per site. Amber indicators appear on redundant links before EtherChannel configuration.
- [x] Verify all six serial DCE/DTE roles
- [ ] Confirm Ethernet port numbers and serial peer assignments
- [x] Complete the addressing plan for 16 VLAN subnets, three intersite links and the ISP link
- [x] Verify SSHv2 and VTY 0–4 settings on all four routers
- [x] Verify SSHv2, VTY and console settings on all six switches
- [ ] Test remote SSH login and Telnet rejection after management addressing
- [x] Verify VLANs, inter-switch trunks and LACP EtherChannel at all three sites
- [ ] Verify spanning-tree roles and configure router-facing trunks and inter-VLAN routing
- [ ] Verify DHCP leases and DNS resolution at each site
- [x] Establish OSPF neighbors and configure NAT overload at Houston
- [ ] Test ACLs, guest isolation and switch port security
- [x] Test EtherChannel member failure and recovery at all three sites
- [ ] Test WAN failure and recovery after OSPF configuration

## Serial cabling and clocking

**December 18 · Houston** — `show controllers serial 0/0/0` and `show controllers serial 0/0/1` both reported `DCE V.35, clock rate 2000000`. HOU-R1 supplies 2 Mbps clocking on each serial interface. 

**December 18 · Dallas** — `show controllers serial 0/0/0` reported `DTE V.35 TX and RX clocks detected`. `show controllers serial 0/0/1` reported `DCE V.35, clock rate 2000000`. Dallas supplies 2 Mbps clocking on S0/0/1. 

**December 18 · Austin** — `show controllers serial 0/0/0` reported `DTE V.35 TX and RX clocks detected`. `show controllers serial 0/0/1` returned the same result. All six roles match the plan.

The topology confirms the three city pairs. Controller output verifies local clocking roles. The exact remote port pairings below still need confirmation.

| Link | First endpoint (DCE) | Second endpoint (DTE) |
|---|---|---|
| Houston–Dallas | HOU-R1 S0/0/0 | DAL-R1 S0/0/0 |
| Houston–Austin | HOU-R1 S0/0/1 | AUS-R1 S0/0/0 |
| Dallas–Austin | DAL-R1 S0/0/1 | AUS-R1 S0/0/1 |

## Houston VLSM plan

All seven subnets fit without overlap. Requirements include the gateway, which uses the first usable address. These are planned assignments. Device configuration and connectivity checks are pending.

| VLAN | Required | Network | Gateway | Last usable | Broadcast |
|---|---:|---|---|---|---|
| 60 · Guest | 100 | 10.10.0.0/25 | 10.10.0.1 | 10.10.0.126 | 10.10.0.127 |
| 10 · IT | 50 | 10.10.0.128/26 | 10.10.0.129 | 10.10.0.190 | 10.10.0.191 |
| 40 · NOC | 40 | 10.10.0.192/26 | 10.10.0.193 | 10.10.0.254 | 10.10.0.255 |
| 20 · HR | 25 | 10.10.1.0/27 | 10.10.1.1 | 10.10.1.30 | 10.10.1.31 |
| 30 · Finance | 20 | 10.10.1.32/27 | 10.10.1.33 | 10.10.1.62 | 10.10.1.63 |
| 50 · Servers | 12 | 10.10.1.64/28 | 10.10.1.65 | 10.10.1.78 | 10.10.1.79 |
| 99 · Management | 10 | 10.10.1.80/28 | 10.10.1.81 | 10.10.1.94 | 10.10.1.95 |

The next available address is 10.10.1.96. VLAN 999 parks unused ports and has no assigned subnet.

## Dallas VLSM plan

The four planned subnets are contiguous and use the first usable address as the gateway. Host counts include the gateway. IT uses all 30 usable addresses in its /27. Device configuration is pending.

| VLAN | Required | Network | Gateway | Last usable | Broadcast |
|---|---:|---|---|---|---|
| 60 · Guest | 75 | 10.20.0.0/25 | 10.20.0.1 | 10.20.0.126 | 10.20.0.127 |
| 10 · IT | 30 | 10.20.0.128/27 | 10.20.0.129 | 10.20.0.158 | 10.20.0.159 |
| 20 · HR | 20 | 10.20.0.160/27 | 10.20.0.161 | 10.20.0.190 | 10.20.0.191 |
| 99 · Management | 10 | 10.20.0.192/28 | 10.20.0.193 | 10.20.0.206 | 10.20.0.207 |

The next free address is 10.20.0.208.

## Austin VLSM plan

Each subnet uses the smallest block that fits its required host count, including the gateway. Finance requires 15 usable addresses, one more than a /28 provides. Its /27 ends at 10.30.0.255, so Management begins at 10.30.1.0.

| VLAN | Required | Network | Mask | First usable (gateway) | Last usable | Broadcast | Usable |
|---|---:|---|---|---|---|---|---:|
| 60 · Guest | 110 | 10.30.0.0/25 | 255.255.255.128 | 10.30.0.1 | 10.30.0.126 | 10.30.0.127 | 126 |
| 10 · IT | 45 | 10.30.0.128/26 | 255.255.255.192 | 10.30.0.129 | 10.30.0.190 | 10.30.0.191 | 62 |
| 20 · HR | 28 | 10.30.0.192/27 | 255.255.255.224 | 10.30.0.193 | 10.30.0.222 | 10.30.0.223 | 30 |
| 30 · Finance | 15 | 10.30.0.224/27 | 255.255.255.224 | 10.30.0.225 | 10.30.0.254 | 10.30.0.255 | 30 |
| 99 · Management | 8 | 10.30.1.0/28 | 255.255.255.240 | 10.30.1.1 | 10.30.1.14 | 10.30.1.15 | 14 |

The next free address is 10.30.1.16. All five ranges are contiguous and non-overlapping. These are planned assignments pending device configuration.

## WAN addressing plan

Each /30 uses mask 255.255.255.252 and provides two usable addresses. The first named router gets the lower address by convention. Confirm the peer interfaces before applying these assignments.

| Link | Network | First router | Second router | Broadcast |
|---|---|---|---|---|
| Houston–Dallas | 10.255.0.0/30 | HOU-R1 10.255.0.1 | DAL-R1 10.255.0.2 | 10.255.0.3 |
| Houston–Austin | 10.255.0.4/30 | HOU-R1 10.255.0.5 | AUS-R1 10.255.0.6 | 10.255.0.7 |
| Dallas–Austin | 10.255.0.8/30 | DAL-R1 10.255.0.9 | AUS-R1 10.255.0.10 | 10.255.0.11 |

The next available /30 is 10.255.0.12/30. Interface configuration and reachability tests are pending.

## ISP addressing plan

The simulated Ethernet handoff uses 203.0.113.0/30 (255.255.255.252). The broadcast address is 203.0.113.3.

| Device | Planned interface | IPv4 address |
|---|---|---|
| HOU-R1 | Gi0/1 | 203.0.113.1 |
| ISP-R1 | Gi0/0 | 203.0.113.2 |

Houston will use the adjacent ISP address, 203.0.113.2, as its default next hop. Interface assignments, reachability and routing remain to be verified in Packet Tracer.

## Houston IOS baseline

On December 18, I set the hostname to `HOU-R1`, disabled DNS lookup, enabled `service password-encryption` and configured an authorized-access MOTD banner. The prompt changed to `HOU-R1#` and `copy running-config startup-config` returned `[OK]`. The visible portion of `show running-config` confirms the MOTD banner and `clock rate 2000000` on both serial ports. Gi0/0–2, S0/0/0, S0/0/1 and Vlan1 were shut down with no IP addresses. VTY 0–4 showed `login`. At this stage, SSH setup was pending. The global DNS lookup and password obfuscation settings were outside the screenshot.

### Houston SSH verification

On December 18, HOU-R1 returned `[OK]` after saving the running configuration to startup configuration. The subsequent `show ip ssh` output confirmed SSH version 2.0, a 60-second authentication timeout and three authentication retries. The router generated a 2048-bit RSA key pair. The final `show running-config | section line vty` output confirmed local authentication (`login local`), SSH-only inbound access (`transport input ssh`) and a five-minute idle timeout (`exec-timeout 5 0`) on VTY lines 0–4. Remote SSH login and Telnet rejection tests remain pending.

## Dallas SSH verification

On December 18, DAL-R1 returned `[OK]` after copying the running configuration to startup configuration. `show ip ssh` confirmed SSH 2.0, a 60-second authentication timeout and three retries. On VTY lines 0–4, `show running-config | section line vty` confirmed local authentication, SSH-only inbound access and a five-minute idle timeout. Remote SSH login and Telnet rejection tests remain pending.

## Austin SSH verification

On December 18, AUS-R1 reported SSH 2.0, a 60-second authentication timeout and three retries. VTY lines 0–4 showed `exec-timeout 5 0`, `login local` and `transport input ssh`. All three site routers now show the same SSH and VTY settings. The Austin screenshot did not show the startup configuration save. Remote SSH login and Telnet rejection tests remain pending.

## ISP router SSH verification

On December 18, ISP-R1 reported SSH 2.0, a 60-second authentication timeout and three retries. VTY lines 0–4 showed `exec-timeout 5 0`, `login local` and `transport input ssh`. All four routers match on these settings. The ISP screenshot did not show a startup configuration save. Remote login and Telnet rejection tests are pending.

## Switch management verification

**HOU-SW1 · December 18** — The startup configuration save returned `[OK]`. SSH 2.0 reported a 60-second authentication timeout and three retries. Both VTY groups (0–4 and 5–15) require local login, accept only SSH and disconnect idle sessions after five minutes. Console 0 also uses local login and a five-minute idle timeout, with synchronous logging enabled. Management VLAN addressing and live login tests are pending.

**HOU-SW2 · December 18** — The save returned `[OK]`. SSH 2.0 showed a 60-second authentication timeout and three retries. VTY 0–4 and 5–15 both showed local login, SSH-only transport and five-minute idle timeouts. Console 0 showed local login, synchronous logging and a five-minute idle timeout. Both Houston switches now match. Remote login testing awaits management addressing.

**DAL-SW2 · December 18** — The startup configuration save returned `[OK]`. SSH 2.0 reported a 60-second authentication timeout and three retries. VTY groups 0–4 and 5–15 both require local login, allow only SSH and apply a five-minute idle timeout. Console 0 uses local login, synchronous logging and the same idle timeout. Remote access testing remains pending.

**DAL-SW1 · December 18** — The startup configuration save returned `[OK]`. SSH 2.0 reported a 60-second authentication timeout and three retries. Both VTY groups (0–4 and 5–15) use local login, SSH-only transport and five-minute idle timeouts. Console 0 uses local login, synchronous logging and a five-minute idle timeout. Both Dallas switches now match. Remote login testing remains pending.

**AUS-SW1 · December 18** — The startup configuration save returned `[OK]`. SSH 2.0 reported a 60-second authentication timeout and three retries. VTY groups 0–4 and 5–15 both require local login, accept only SSH and disconnect idle sessions after five minutes. Console 0 uses local login, synchronous logging and a five-minute idle timeout. Remote access testing remains pending.

**AUS-SW2 · December 18** — The startup configuration save returned `[OK]`. SSH 2.0 reported a 60-second authentication timeout and three retries. Both VTY groups (0–4 and 5–15) showed local login, SSH-only transport and a five-minute idle timeout. Console 0 showed synchronous logging, local login and a five-minute idle timeout.

**Configuration checkpoint · 10/10 devices** — All four routers and six switches showed the expected SSH and VTY settings. Live login tests await management addressing.

## Houston VLAN verification

**HOU-SW1 · Initial check** — `show vlan brief` listed VLANs 10 (IT), 20 (HR), 30 (FINANCE) and 40 (NOC) as active. VLANs 50 (SERVERS), 60 (GUEST), 99 (MANAGEMENT) and 999 (PARKING_LOT) were missing. All 24 FastEthernet and both GigabitEthernet ports remained in VLAN 1. 

**HOU-SW1 · Resolved** — After adding VLANs 50, 60, 99 and 999, the startup configuration save returned `[OK]`. A second `show vlan brief` confirmed all eight planned VLANs active with the correct names. All 26 physical ports still appeared under VLAN 1. Access port assignments and trunking remain pending.

**HOU-SW2 · VLANs verified** — `show vlan brief` confirmed all eight planned VLANs active with the same names as HOU-SW1. VLAN 1 still contained Fa0/1–24 and Gi0/1–2. The screenshot did not show a save confirmation. Access port assignments and trunk verification remain pending.

## Dallas VLAN verification

**DAL-SW1** — `show vlan brief` showed all five planned VLANs active with the expected names. VLAN 10 is IT, 20 is HR, 60 is GUEST, 99 is MANAGEMENT and 999 is PARKING_LOT. All 26 physical ports (Fa0/1–24 and Gi0/1–2) remained in VLAN 1 before access port and trunk configuration.

**DAL-SW2** — `show vlan brief` confirmed the same five active VLANs as DAL-SW1 (10 IT, 20 HR, 60 GUEST, 99 MANAGEMENT and 999 PARKING_LOT). Fa0/1–24 and Gi0/1–2 still belonged to VLAN 1. Access port and trunk configuration remain pending.

## Austin VLAN verification

**AUS-SW1** — `show vlan brief` confirmed all six planned VLANs active with the expected names (10 IT, 20 HR, 30 FINANCE, 60 GUEST, 99 MANAGEMENT and 999 PARKING_LOT). Fa0/1–24 and Gi0/1–2 remained in VLAN 1 before access port and trunk configuration.

**AUS-SW2** — All six planned VLANs matched AUS-SW1 and were active. Fa0/1–24 and Gi0/1–2 remained in VLAN 1.

**VLAN creation verified on all six switches.** Houston has eight planned VLANs per switch, Dallas five and Austin six. This check establishes VLAN presence only. Access port membership, trunks and endpoint connectivity still need testing.

## Houston endpoint placement

The topology screenshot shows 10 PCs and two servers connected across the two Houston switches. Each switch serves one PC per department and one server. The port numbers below are planned. Verify cable endpoints in Packet Tracer before assigning access VLANs.

| Port | HOU-SW1 | HOU-SW2 | VLAN |
|---|---|---|---|
| Fa0/1 | HOU-IT-PC1 | HOU-IT-PC2 | 10 |
| Fa0/2 | HOU-HR-PC1 | HOU-HR-PC2 | 20 |
| Fa0/3 | HOU-FIN-PC1 | HOU-FIN-PC2 | 30 |
| Fa0/4 | HOU-NOC-PC1 | HOU-NOC-PC2 | 40 |
| Fa0/5 | HOU-SRV01 | HOU-SRV02 | 50 |
| Fa0/6 | HOU-GUEST-PC1 | HOU-GUEST-PC2 | 60 |

Reserve Fa0/23–24 for the planned EtherChannel. Both switches match the planned access VLANs. IP connectivity remains untested.

**HOU-SW1 port check** — The complete `show interfaces status` output showed Fa0/1–6 and Fa0/23–24 connected at 100 Mbps, full duplex. Fa0/7–22 and Gi0/1–2 showed `notconnect`. All 26 ports were in VLAN 1. The planned router uplink on Gi0/1 has no active link, consistent with the earlier shutdown on HOU-R1 Gi0/0. Confirm cable destinations separately. Reserve Fa0/23–24 and both Gigabit ports during endpoint configuration.

**HOU-SW1 access port commands** — The two CLI captures show access mode, VLAN assignments, PortFast and BPDU Guard commands for Fa0/1–6 in VLANs 10, 20, 30, 40, 50 and 60 respectively. The second capture confirms BPDU Guard on Fa0/5 and the guest configuration on Fa0/6. A follow-up `show vlan brief` confirmed Fa0/1–6 in VLANs 10, 20, 30, 40, 50 and 60 respectively. Fa0/7–24 and Gi0/1–2 remained in VLAN 1. VLANs 99 and 999 had no assigned ports. The save confirmation for these changes was outside the capture.

**HOU-SW2 access VLANs** — `show vlan brief` confirmed Fa0/1–6 in VLANs 10, 20, 30, 40, 50 and 60 respectively. Fa0/7–24 and Gi0/1–2 remained in VLAN 1. VLANs 99 and 999 had no assigned ports. The output confirms membership only. PortFast, BPDU Guard and the configuration save were outside this capture.

## Dallas endpoint plan

The topology screenshot confirms six Dallas PCs with green link indicators. DAL-SW1 connects to the three PC1 endpoints and DAL-SW2 connects to the three PC2 endpoints. Each switch serves IT, HR and Guest. The DAL-SW1 `show vlan brief` output confirmed Fa0/1 in VLAN 10 (IT), Fa0/2 in VLAN 20 (HR) and Fa0/6 in VLAN 60 (GUEST). VLANs 99 and 999 had no assigned ports. The DAL-SW2 output confirmed the same three assignments. All six Dallas access VLAN assignments match the plan. The VLAN tables do not verify physical cable destinations.

| Port | DAL-SW1 | DAL-SW2 | VLAN |
|---|---|---|---|
| Fa0/1 | DAL-IT-PC1 | DAL-IT-PC2 | 10 |
| Fa0/2 | DAL-HR-PC1 | DAL-HR-PC2 | 20 |
| Fa0/6 | DAL-GUEST-PC1 | DAL-GUEST-PC2 | 60 |

## Austin endpoint plan

The topology shows all eight Austin PCs cabled, with one IT, HR, Finance and Guest PC per switch. This brings the lab to 24 PCs, two servers, six switches and four routers. The AUS-SW2 ends of the Finance and Guest links appeared amber at capture time. Recheck forwarding after convergence. AUS-SW1 `show vlan brief` confirmed Fa0/1 in VLAN 10, Fa0/2 in VLAN 20, Fa0/3 in VLAN 30 and Fa0/6 in VLAN 60. VLANs 99 and 999 had no assigned ports. The AUS-SW2 prompt and VLAN table confirmed the same four assignments. All 26 planned access ports across six switches now match their VLANs. End-to-end connectivity remains untested.

| Port | AUS-SW1 | AUS-SW2 | VLAN |
|---|---|---|---|
| Fa0/1 | AUS-IT-PC1 | AUS-IT-PC2 | 10 |
| Fa0/2 | AUS-HR-PC1 | AUS-HR-PC2 | 20 |
| Fa0/3 | AUS-FIN-PC1 | AUS-FIN-PC2 | 30 |
| Fa0/6 | AUS-GUEST-PC1 | AUS-GUEST-PC2 | 60 |

## VLAN 99 management plan

Proposed static switch virtual interface addresses use the next two usable addresses after each planned router gateway. Reserve all three addresses at each site from dynamic allocation.

| Site | Subnet | Gateway | SW1 | SW2 |
|---|---|---|---|---|
| Houston | 10.10.1.80/28 | 10.10.1.81 | 10.10.1.82 | 10.10.1.83 |
| Dallas | 10.20.0.192/28 | 10.20.0.193 | 10.20.0.194 | 10.20.0.195 |
| Austin | 10.30.1.0/28 | 10.30.1.1 | 10.30.1.2 | 10.30.1.3 |

Verify the configured address first. The VLAN 99 interface may remain down until an active port forwards VLAN 99. Test gateway reachability and SSH after trunking and routing are in place.

**HOU-SW1 configuration** — The CLI accepted 10.10.1.82/28 on Vlan99, `no shutdown` and default gateway 10.10.1.81. IOS reported the interface state up. Earlier filename parsing errors preceded the configuration. The final `copy running-config startup-config` returned `[OK]`. `show ip interface brief` confirmed Vlan99 at 10.10.1.82 with status up and protocol down. The running configuration confirmed `ip default-gateway 10.10.1.81`. Fa0/23 and Fa0/24 were up/up, but their prior VLAN table showed VLAN 1. Recheck Vlan99 after a trunk forwards VLAN 99. Gateway reachability and remote SSH remain untested.

**HOU-SW2 management check** — The running configuration confirmed `ip default-gateway 10.10.1.81`. The filtered `show ip interface brief | include Vlan99` output confirmed 10.10.1.83 with status up and protocol down. Both Houston SVIs show up/down before trunking. Recheck after VLAN 99 is forwarding and test reachability between switches.

**DAL-SW1 management check** — The CLI accepted 10.20.0.194/28 on VLAN 99 and the startup configuration save returned `[OK]`. The filtered interface output confirmed 10.20.0.194 with status up and protocol down. The running configuration confirmed gateway 10.20.0.193. Recheck the line protocol after VLAN 99 is forwarding.

**DAL-SW2 management check** — VLAN 99 was configured with 10.20.0.195/28 and the startup configuration save returned `[OK]`. The interface output confirmed 10.20.0.195 with status up and protocol down. The running configuration confirmed gateway 10.20.0.193. Both Dallas switches showed up/down before trunking. Recheck once VLAN 99 is forwarding.

**AUS-SW2 management check** — VLAN 99 was configured with 10.30.1.3/28 and the startup configuration save returned `[OK]`. The interface output confirmed 10.30.1.3 with status up and protocol down. The running configuration confirmed gateway 10.30.1.1. Recheck the protocol after VLAN 99 is forwarding.

**AUS-SW1 management check** — The startup configuration save returned `[OK]`. VLAN 99 showed 10.30.1.2 with status up and protocol down. The running configuration confirmed gateway 10.30.1.1.

**Pre-trunk baseline** — All six switches showed their planned management IP and default gateway. All six VLAN 99 interfaces were up/down. Before bundling the Houston links, verify both physical peers with `show cdp neighbors`. After trunking, recheck VLAN 99 and test each site's switch pair locally.

## Houston EtherChannel

**CDP verification** — On HOU-SW1, `show cdp neighbors` identified HOU-SW2 (2960) on both links. Local Fa0/23 connects to remote Fa0/23 and local Fa0/24 connects to remote Fa0/24.

**HOU-SW1 LACP verified** — `show etherchannel summary` reported `Po1(SU)` with protocol `LACP` and members `Fa0/23(P) Fa0/24(P)`. The Layer 2 port-channel is in use and both links are bundled. **Trunk verified on HOU-SW1** — Po1 showed 802.1Q trunking with native VLAN 1. VLANs 10, 20, 30, 40, 50, 60 and 99 were allowed, active, forwarding and unpruned.

**Management ping troubleshooting** — Both attempts targeted `10.0.1.83` and returned 0/5 each. HOU-SW2 uses `10.10.1.83`. The first corrected ping from HOU-SW1 to `10.10.1.83` returned `..!!!` (3/5, 60%). The first two probes timed out and the last three received replies. The cause of the timeouts is unconfirmed. The repeat ping from HOU-SW1 to `10.10.1.83` returned `!!!!!` (5/5, 100%). This establishes the pre-failure baseline. 

**December 19 · Single-link test** — HOU-SW1 showed `Po1(SU)`, `Fa0/23(D)` and `Fa0/24(P)`. With Fa0/23 down, the first ping to 10.10.1.83 returned `..!!!` (3/5). The last three replies confirm reachability over the remaining member. The test does not establish uninterrupted service or the cause of the two timeouts. The follow-up ping from HOU-SW1 to 10.10.1.83 returned `!!!!!` (5/5). The retry screenshot shows the ping only. The preceding summary is the latest direct evidence of member state. **Recovery verified** — HOU-SW1 again showed `Po1(SU)` with LACP and both `Fa0/23(P)` and `Fa0/24(P)`. All five pings to HOU-SW2 at 10.10.1.83 succeeded after restoration.

| Houston test | Replies |
|---|---|
| Baseline | 5/5 |
| Fa0/23 down, first test | 3/5 |
| Follow-up before restoration | 5/5 |
| Both members bundled again | 5/5 |

## Dallas EtherChannel

**CDP verification** — DAL-SW1 identified DAL-SW2 (Catalyst 2960) on both links. Fa0/23 connects to Fa0/23 and Fa0/24 connects to Fa0/24. 

**Dallas baseline** — DAL-SW1 reported LACP `Po1(SU)` with `Fa0/23(P)` and `Fa0/24(P)`. The 802.1Q trunk used native VLAN 1 and showed VLANs 10, 20, 60 and 99 allowed, active, forwarding and unpruned. VLAN 99 (10.20.0.194) changed from up/down to up/up. Pings to DAL-SW2 (10.20.0.195) returned 3/5 and then 5/5. The cause of the first two timeouts is unconfirmed. 

**Dallas single-link test** — DAL-SW1 reported `Po1(SU)` with `Fa0/23(P)` and `Fa0/24(D)`. All five probes to DAL-SW2 (10.20.0.195) received replies while Fa0/24 was down. A follow-up ping also returned 5/5. The ping confirmed reachability. A separate `show etherchannel summary` on DAL-SW1 then confirmed recovery with `Po1(SU)`, protocol LACP, `Fa0/23(P)` and `Fa0/24(P)`. Both members were bundled again.

## Austin EtherChannel

**CDP verification** — AUS-SW1 identified AUS-SW2 (Catalyst 2960) on both links. Fa0/23 connects to Fa0/23 and Fa0/24 connects to Fa0/24. 

**Austin baseline** — AUS-SW1 reported LACP `Po1(SU)` with `Fa0/23(P)` and `Fa0/24(P)`. The 802.1Q trunk used native VLAN 1. VLANs 10, 20, 30, 60 and 99 were allowed, active, forwarding and unpruned. VLAN 99 (10.30.1.2) changed from up/down to up/up. All five probes to AUS-SW2 (10.30.1.3) received replies. 

**Austin single-link test** — AUS-SW1 showed LACP `Po1(SU)` with `Fa0/23(D)` and `Fa0/24(P)`. All five probes to AUS-SW2 (10.30.1.3) received replies with only Fa0/24 bundled. **Recovery verified** — AUS-SW1 reported `Po1(SU)` with `Fa0/23(P)` and `Fa0/24(P)`. All five post-restoration pings to 10.30.1.3 received replies.

**Three-site result** — Each switch pair demonstrated management reachability with a single member and both members bundled after recovery. These tests cover local switch redundancy. WAN failover remains untested.

## Houston router-on-a-stick

**Physical uplink verified** — HOU-R1 reported Gi0/0 up/up with no IP address. CDP confirmed the neighbor as HOU-SW1 (2960) on Gi0/1. The startup configuration save returned `[OK]`. 

**Houston gateway check** — All seven Gi0/0 subinterfaces showed the planned addresses and up/up status. The save returned `[OK]`. The first page of `show ip route` displayed six connected networks (VLANs 60, 10, 40, 20, 30 and 50) and five local /32 routes. The output paused at the server subnet. Confirm the remaining local and management routes, Gi0/1 trunk forwarding and endpoint connectivity separately.

**Initial VLAN 99 pings** — HOU-R1 received `..!!!` (3/5) from both HOU-SW1 (10.10.1.82) and HOU-SW2 (10.10.1.83). The first two probes to each switch timed out. The cause remains unconfirmed. Repeat both pings to check for persistent loss. These tests cover management reachability within VLAN 99 only.

**Houston trunk verification** — HOU-SW1 returned `[OK]` after saving. Both Gi0/1 (to HOU-R1) and Po1 (to HOU-SW2) showed 802.1Q trunking with native VLAN 1. VLANs 10, 20, 30, 40, 50, 60 and 99 were allowed, active, forwarding and unpruned on both trunks. **Repeat management tests** — HOU-R1 received 5/5 replies from 10.10.1.82 and 5/5 from 10.10.1.83. Both ARP entries remained on Gi0/0.99. This verifies management connectivity within VLAN 99. The next test uses HOU-IT-PC1 and HOU-HR-PC2 to check routing between VLANs 10 and 20 across the switch pair.

**Houston ARP verification** — `show ip arp` on HOU-R1 showed distinct MAC addresses for HOU-SW1 (10.10.1.82) and HOU-SW2 (10.10.1.83) on GigabitEthernet0/0.99. Both entries were two minutes old. The table confirms address resolution, but the cause of the earlier ping timeouts remains unconfirmed.

**Endpoint troubleshooting** — The window title identified HOU-HR-PC1 as the source. It received 0/4 replies twice from 10.10.0.129 and 0/4 each from 10.10.1.1 and 10.10.1.2. Its IPv4 settings were outside the capture. Check the source configuration before diagnosing routing. On December 20, HOU-IT-PC1 received 0/4 replies from each target: its planned gateway (10.10.0.129), the HR gateway (10.10.1.1) and the planned HR endpoint (10.10.1.2). The original cause remains unconfirmed.

**Houston inter-VLAN retest** — HOU-IT-PC1 FastEthernet0 showed 10.10.0.130/26 with gateway 10.10.0.129. Both the IT gateway (10.10.0.129) and HR gateway (10.10.1.1) replied 4/4. The HR endpoint (10.10.1.2) replied 3/4 after the first probe timed out. This confirms IT-to-HR ICMP reachability before ACLs. The timeout cause is unconfirmed. The IT-to-HR retry returned 4/4 replies with TTL 127. Traceroute reached 10.10.0.129 (HOU-R1, IT gateway) at hop 1 and 10.10.1.2 (HR endpoint) at hop 2. HOU-HR-PC2 showed 10.10.1.2/27 with gateway 10.10.1.1 and received 4/4 replies from HOU-R1's IT gateway (10.10.0.129). The reverse endpoint ping to HOU-IT-PC1 (10.10.0.130) returned 4/4 replies with TTL 127. After removing a trailing period from the destination, traceroute showed 10.10.1.1 at hop 1 and 10.10.0.130 at hop 2. This establishes bidirectional ICMP reachability between the two test PCs before ACLs.

## Dallas router-on-a-stick

**Physical link verified** — DAL-R1 showed Gi0/0 up/up with no IP address. CDP identified DAL-SW1 (2960) on Gi0/1. 

**Dallas router verification** — All four Gi0/0 subinterfaces showed up/up. The routing table contained the four planned connected networks and four corresponding local /32 routes.

| VLAN | Connected network | Local gateway |
|---|---|---|
| 10 | 10.20.0.128/27 | 10.20.0.129 |
| 20 | 10.20.0.160/27 | 10.20.0.161 |
| 60 | 10.20.0.0/25 | 10.20.0.1 |
| 99 | 10.20.0.192/28 | 10.20.0.193 |

No default route was installed. DAL-R1 returned `[OK]` after saving. Initial VLAN 99 pings to DAL-SW1 (10.20.0.194) and DAL-SW2 (10.20.0.195) each returned `..!!!` (3/5). Both switches responded after two timeouts. The cause is unconfirmed. On retest, DAL-R1 received 5/5 replies from each switch (10/10 total). The ARP table showed distinct MAC addresses for 10.20.0.194 and 10.20.0.195 on GigabitEthernet0/0.99. DAL-SW1 confirmed 802.1Q trunking on Gi0/1 and Po1 with native VLAN 1. Both trunks showed VLANs 10, 20, 60 and 99 allowed, active, forwarding and unpruned. **Dallas IT-to-HR baseline** — Both gateways (10.20.0.129 and 10.20.0.161) replied 4/4. DAL-HR-PC2 (10.20.0.162) replied 3/4 after one initial timeout. Traceroute showed the IT gateway at hop 1 and the HR endpoint at hop 2. The timeout cause is unconfirmed. The IT-to-HR retry is still pending.

**Dallas HR-to-IT baseline** — DAL-HR-PC2 received 4/4 replies from DAL-IT-PC1 (10.20.0.130). Traceroute reached the HR gateway (10.20.0.161) at hop 1 and the IT endpoint at hop 2. Both directions have demonstrated ICMP reachability before ACLs.

## Austin router-on-a-stick

**Physical uplink verified** — AUS-R1 showed Gi0/0 up/up with no IP address. CDP confirmed AUS-SW1 (2960) on Gi0/1. The startup configuration save returned `[OK]`. All five planned gateways on Gi0/0.10, .20, .30, .60 and .99 showed up/up. The routing table listed five connected networks and five local /32 routes.

**Austin management check** — AUS-R1 received 3/5 replies from each switch (10.30.1.2 and 10.30.1.3). Each test began with two timeouts. Both addresses appeared in the ARP table on Gi0/0.99. The timeout cause remains unconfirmed. AUS-R1 received 5/5 replies from each switch on retest (10/10 total). AUS-SW1 confirmed 802.1Q trunking on Gi0/1 and Po1 with native VLAN 1. Both trunks showed VLANs 10, 20, 30, 60 and 99 allowed, active, forwarding and unpruned. 

**Austin IT-to-HR baseline** — AUS-IT-PC1 received 4/4 replies from each gateway (10.30.0.129 and 10.30.0.193). The first probe to AUS-HR-PC2 (10.30.0.194) timed out and the next three succeeded. Traceroute showed the IT gateway at hop 1 and the HR endpoint at hop 2. The timeout cause is unconfirmed. The IT-to-HR retry remains pending.

**Austin HR-to-IT baseline** — AUS-HR-PC2 received 4/4 replies from AUS-IT-PC1 (10.30.0.130). Traceroute showed 10.30.0.193 (HR gateway) at hop 1 and 10.30.0.130 at hop 2. The IT and HR test hosts at each of the three sites have now demonstrated bidirectional ICMP reachability within their respective sites before ACLs.

## WAN interface verification

**HOU-R1** — `show ip interface brief` confirmed Serial0/0/0 at 10.255.0.1 and Serial0/0/1 at 10.255.0.5. Both showed down/down with no administrative shutdown. Recheck after enabling the branch interfaces and verify the serial peer mappings before OSPF.

**DAL-R1** — Serial0/0/0 (10.255.0.2) showed up/up. All five probes to HOU-R1 (10.255.0.1) succeeded with 7/12/17 ms minimum/average/maximum round-trip time. Serial0/0/1 (10.255.0.9) showed down/down before Austin activation. The CDP table had no entries at capture time. Repeat discovery to verify physical peers. The ping tested the directly connected WAN link only.

**AUS-R1** — Serial0/0/0 (10.255.0.6) and Serial0/0/1 (10.255.0.10) both showed up/up. Austin reached Houston (10.255.0.5) and Dallas (10.255.0.9) with 5/5 replies each. CDP showed no entries at capture time. All three WAN pairs have now passed direct peer pings in one direction. Remote LAN reachability requires separate endpoint tests.

## OSPF Area 0

**HOU-R1** — Process 1 reported router ID 1.1.1.1, one normal area and all seven Houston VLAN subinterfaces passive. Both serial neighbors reached FULL.

| Neighbor | Peer address | Houston interface | Remote VLAN routes |
|---|---|---|---|
| Dallas (2.2.2.2) | 10.255.0.2 | Serial0/0/0 | 4 |
| Austin (3.3.3.3) | 10.255.0.6 | Serial0/0/1 | 5 |

Houston learned all nine branch VLAN prefixes with administrative distance 110 and cost 65. The Dallas–Austin link (10.255.0.8/30) had two equal-cost next hops, 10.255.0.2 and 10.255.0.6, at cost 128. Dallas subsequently confirmed the direct Dallas–Austin adjacency.

**DAL-R1** — Both neighbors were FULL. Houston (1.1.1.1) appeared via 10.255.0.1 on Serial0/0/0 and Austin (3.3.3.3) via 10.255.0.10 on Serial0/0/1. Dallas learned all seven Houston and five Austin VLAN routes at cost 65. The Houston–Austin WAN subnet (10.255.0.4/30) had two equal-cost paths via those same next hops at cost 128. 

**AUS-R1** — Houston (1.1.1.1) was FULL via 10.255.0.5 on Serial0/0/0 and Dallas (2.2.2.2) was FULL via 10.255.0.9 on Serial0/0/1. Austin learned all seven Houston and four Dallas VLAN routes at cost 65. The Houston–Dallas WAN subnet (10.255.0.0/30) had two equal-cost paths via those same next hops at cost 128.

**Routing checkpoint** — All three routers showed two FULL neighbors and all expected remote VLAN routes. Branch passive-interface verification remains pending.

**Initial intercity endpoint test** — Both Dallas (10.20.0.130) and Austin (10.30.0.130) returned 0/4 replies. The capture did not show the source PC name, IP settings or traceroutes. The follow-up `ipconfig` showed FastEthernet0 at 10.10.0.130 with mask 255.255.255.192 and gateway 10.10.0.129, matching the Houston IT plan. Follow-up pings returned 0/4 each from the Houston IT gateway (10.10.0.129), Dallas WAN (10.255.0.2), Dallas IT gateway (10.20.0.129) and Dallas IT PC (10.20.0.130). The local gateway test does not require OSPF. Confirm the source device, ARP resolution and VLAN 10 path before troubleshooting WAN routing. HOU-SW1 Fa0/1 (HOU-IT-PC1) was up/up at 100 Mbps full duplex with zero input and CRC errors. VLAN 10 had dynamic MAC entries on Fa0/1 and Gi0/1. The Fa0/1 counters showed 956 broadcasts out of 956 input packets. The PC ARP cache mapped 10.10.0.129 to 0001.4364.a301, matching the VLAN 10 entry on Gi0/1. HOU-R1 then pinged 10.10.0.130 twice with 0/5 replies each time. HOU-R1 Gi0/0 and Gi0/0.10 were up/up. The IT subinterface showed `encapsulation dot1Q 10` and 10.10.0.129/26. `show access-lists` returned no entries. HOU-SW1 was the VLAN 10 root bridge with Fa0/1, Gi0/1 and Po1 all designated and forwarding. HOU-R1 showed 10.10.0.130 at 0060.701A.2C72 on Gi0/0.20 (age 21 minutes), inconsistent with the IT subnet on Gi0/0.10 and the MAC ending in 6D27 on Fa0/1. Follow-up pings from HOU-R1 to 10.10.0.130 recovered to 4/5 and then 5/5. The refreshed ARP table placed 10.10.0.130 on Gi0/0.10 with the MAC ending in 6D27 seen on Fa0/1. HR host 10.10.1.2 remained on Gi0/0.20. The original mismatch is resolved, but its cause remains unconfirmed. 

**HOU-IT-PC1 baseline before WAN failover** — All 12 probes succeeded. Both remote traces completed over the direct serial links.

| Destination | Replies | Average RTT | Observed path from HOU-IT-PC1 |
|---|---:|---:|---|
| Houston gateway | 4/4 | 1 ms | 10.10.0.129 (ping only) |
| Dallas IT | 4/4 | 3 ms | 10.10.0.129 → 10.255.0.2 → 10.20.0.130 |
| Austin IT | 4/4 | 12 ms | 10.10.0.129 → 10.255.0.6 → 10.30.0.130 |

**WAN failover on HOU-R1** — With Serial0/0/0 administratively down, Serial0/0/1 remained up/up. Austin (3.3.3.3) was the only FULL neighbor. All four Dallas LAN routes shifted from 10.255.0.2 to 10.255.0.6 through Austin. Their OSPF cost increased from 65 to 129. During the outage, HOU-IT-PC1 received 4/4 replies from Dallas (2 ms minimum, 22 ms average, 56 ms maximum). The trace grew from three to four hops: 10.10.0.129 → 10.255.0.6 (Austin) → 10.255.0.9 (Dallas) → 10.20.0.130. This verifies connectivity after convergence. 

**WAN recovery on HOU-R1** — Both serial interfaces returned to up/up and both neighbors (Dallas 2.2.2.2 and Austin 3.3.3.3) showed FULL. All four Dallas LAN routes returned to 10.255.0.2 on Serial0/0/0 at cost 65. After recovery, HOU-IT-PC1 received 4/4 replies from Dallas (7 ms minimum, 13 ms average, 23 ms maximum). The original three-hop path returned: 10.10.0.129 → 10.255.0.2 → 10.20.0.130.

### Phase 8 — Server connectivity

HOU-SRV01 received 4/4 replies from each gateway (Houston 10.10.1.65, Dallas 10.20.0.129 and Austin 10.30.0.129). The first two pings to 10.10.1.67 returned 0/4 each because HOU-SRV02 had not been configured. After configuration, HOU-SRV01 received 4/4 replies from HOU-SRV02 (2 ms average). This confirms IP connectivity within VLAN 50. DNS resolution remains untested.

**Houston IT DHCP pool** — HOU-SRV01 lists HOU-IT with 51 addresses (10.10.0.140–10.10.0.190), mask 255.255.255.192, gateway 10.10.0.129 and DNS server 10.10.1.67. The service initially showed Off. HOU-IT-PC2 subsequently reported 10.10.0.140/26 on FastEthernet0 with gateway 10.10.0.129, DHCP server 10.10.1.66 and DNS server 10.10.1.67. This verifies DHCP delivery from VLAN 50 to VLAN 10. DNS lookups remain untested.

**Houston pool review** — DHCP was On. HR and Finance matched the plan. The corrected Guest range is 10.10.0.10–10.10.0.126 (117 addresses) and the corrected NOC range is 10.10.0.200–10.10.0.254 (55 addresses). All five custom pools match the plan. HOU-R1 initially showed `ip helper-address 10.10.1.66` only on Gi0/0.10. The updated running configuration confirms the helper on all five client subinterfaces (.10, .20, .30, .40 and .60). Server and management VLANs remain static. HOU-HR-PC1 showed DHCP selected with 10.10.1.6/27, gateway 10.10.1.1 and DNS 10.10.1.67. HOU-FIN-PC1 showed DHCP selected with 10.10.1.37/27, gateway 10.10.1.33 and DNS 10.10.1.67. HOU-NOC-PC1 showed DHCP selected with 10.10.0.200/26, gateway 10.10.0.193 and DNS 10.10.1.67. HOU-GUEST-PC1 showed DHCP selected with 10.10.0.10/25, gateway 10.10.0.1 and DNS 10.10.1.67. One client in each of the five Houston client VLANs now shows the expected DHCP settings.

**Dallas DHCP pool review** — DAL-IT and DAL-GUEST match the addressing plan. DAL-HR initially showed 255.255.255.128 (/25) instead of 255.255.255.224 (/27) for VLAN 20 (10.20.0.160/27). Keep gateway 10.20.0.161 and the 26-address range 10.20.0.165–10.20.0.190. DAL-R1 confirms `ip helper-address 10.10.1.66` on Gi0/0.10, Gi0/0.20 and Gi0/0.60. VLAN 99 has no helper. The HR router interface uses the correct /27 mask. DAL-IT-PC2 showed DHCP selected with 10.20.0.132/27, gateway 10.20.0.129 and DNS 10.10.1.67. The screenshot did not show the DHCP server identifier or ping results. DAL-HR-PC1 showed DHCP selected with 10.20.0.165, the correct 255.255.255.224 (/27) mask, gateway 10.20.0.161 and DNS 10.10.1.67. DAL-GUEST-PC1 reported a successful DHCP request with 10.20.0.10/25, gateway 10.20.0.1 and DNS 10.10.1.67. One client in each Dallas client VLAN now has the expected settings. A subsequent DAL-IT-PC2 capture showed 10.20.0.133/27 and identified 10.10.1.66 as the DHCP server. All four pings to that server succeeded. The trace followed 10.20.0.129 → 10.255.0.1 → 10.10.1.66. The first ping probe to 10.10.1.67 timed out and the next three succeeded. DNS resolution remains untested.

**Austin DHCP pool review** — HOU-SRV01 lists all 12 custom pools and confirms the corrected Dallas HR /27 mask. Austin IT (10.30.0.140–190), HR (10.30.0.200–222), Finance (10.30.0.230–254) and Guest (10.30.0.10–126) match the planned ranges, gateways, subnet masks and DNS server (10.10.1.67). AUS-R1 shows `ip helper-address 10.10.1.66` on Gi0/0.10 (IT), Gi0/0.20 (HR), Gi0/0.30 (Finance) and Gi0/0.60 (Guest). Management VLAN 99 has no helper. AUS-IT-PC2 showed DHCP selected with 10.30.0.140/26, gateway 10.30.0.129 and DNS 10.10.1.67. AUS-HR-PC1 showed DHCP selected with 10.30.0.200/27, gateway 10.30.0.193 and DNS 10.10.1.67. AUS-FIN-PC1 reported a successful DHCP request with 10.30.0.230/27, gateway 10.30.0.225 and DNS 10.10.1.67. AUS-GUEST-PC1 showed DHCP selected with 10.30.0.10/25, gateway 10.30.0.1 and DNS 10.10.1.67. One client in each of the 12 client VLANs across Houston, Dallas and Austin now shows the expected DHCP settings. Austin IT (10.30.0.140/26) identified 10.10.1.66 as its DHCP server. The trace completed via 10.30.0.129 → 10.255.0.5 → 10.10.1.66. Both ping runs targeted 10.10.1.67 and returned 4/4 replies each. A separate ping to 10.10.1.66 and DNS name resolution were not shown.

**Centralized DNS** — HOU-SRV02 (10.10.1.67) shows DNS enabled with five A records. HOU-IT-PC2 queried 10.10.1.67 and resolved hou-srv01.cannon.test to 10.10.1.66 and hou-srv02.cannon.test to 10.10.1.67. Hostname pings to dal-r1.cannon.test, aus-r1.cannon.test and hou-srv01.cannon.test each returned 4/4 replies. The Dallas test sequence resolved hou-srv02.cannon.test to 10.10.1.67. Hostname pings to hou-srv01.cannon.test (10.10.1.66) and aus-r1.cannon.test (10.30.1.1) each returned 4/4 replies. The source PC name was cropped out. Dallas source confirmation remains pending. AUS-IT-PC2 queried 10.10.1.67 and resolved hou-srv01.cannon.test to 10.10.1.66. Hostname pings to hou-r1.cannon.test (10.10.1.81) and dal-r1.cannon.test (10.20.0.193) each returned 4/4 replies.

### Phase 9 — ISP connectivity and NAT/PAT

HOU-R1 Gi0/1 (203.0.113.1) showed up/up. CDP confirmed ISP-R1 Gi0/0 as the peer. The first ping to 203.0.113.2 timed out on the first probe and received four consecutive replies (4/5). The cause of the timeout is unconfirmed.

**Houston default route** — HOU-R1 installed `S* 0.0.0.0/0 [1/0] via 203.0.113.2`. Both the ISP peer (203.0.113.2) and simulated destination (198.51.100.1) returned 5/5 replies. Traceroute to 198.51.100.1 showed one hop at 203.0.113.2. DAL-R1 learned `O*E2 0.0.0.0/0 [110/1] via 10.255.0.1` on Serial0/0/0 and listed Houston as its gateway of last resort. AUS-R1 learned `O*E2 0.0.0.0/0 [110/1] via 10.255.0.5` on Serial0/0/0. Both branches now use Houston as their gateway of last resort. HOU-R1 reported a successful configuration save. NAT statistics show Gi0/1 outside and both serial links plus seven LAN subinterfaces inside. ACL 1 permits the three site /16 networks. The initial capture showed zero translations, hits and misses, with no dynamic mapping displayed. The running configuration subsequently confirmed `ip nat inside source list 1 interface GigabitEthernet0/1 overload`. Eight active ICMP translations mapped Austin (10.30.0.140) and Dallas (10.20.0.133) to 203.0.113.1 for destination 198.51.100.1. ACL 1 recorded eight matches per site. Four translations had expired. A follow-up capture showed four ICMP translations from Houston (10.10.0.140) to 203.0.113.1 for 198.51.100.1 (identifiers 21–24). Together the captures verify PAT for all three sites. DAL-IT-PC1 reached 198.51.100.1 with 3/4 replies (first probe timed out, 6 ms average among replies). This was a different client from the earlier Dallas PC2 test. AUS-IT-PC1 received 4/4 replies from 198.51.100.1 (2 ms minimum, 5 ms average, 9 ms maximum). AUS-IT-PC2 also received 4/4 replies twice (15 ms and 5 ms averages). Between runs, output showed 10.30.0.140 with mask 255.255.255.240 and gateway 0.0.0.0, inconsistent with the earlier /26 lease and gateway 10.30.0.129. A follow-up `ipconfig /all` confirmed the /28 mask and 0.0.0.0 gateway on FastEthernet0, with DHCP server 10.10.1.66 and DNS 10.10.1.67. The mask and gateway match the default serverPool, but the issuing pool is unconfirmed. The next `ipconfig /all` on the same adapter confirmed recovery to 10.30.0.140/26 with gateway 10.30.0.129, DHCP server 10.10.1.66 and DNS 10.10.1.67. The cause of the temporary discrepancy remains unknown. HOU-IT-PC2 received 12/12 replies from 198.51.100.1 across three runs. Like Austin, Houston briefly showed a /28 mask and 0.0.0.0 gateway. Both renewals showed 10.10.0.140/26 and gateway 10.10.0.129. The final ping returned 4/4 after renewal. DAL-IT-PC2 also showed a temporary /28 mask and 0.0.0.0 gateway. Renewal restored 10.20.0.133/27 with gateway 10.20.0.129, DHCP 10.10.1.66 and DNS 10.10.1.67. The subsequent ping to 198.51.100.1 returned 4/4 replies (4 ms average). Phase 9 PAT and simulated external reachability passed at all three sites. The recurring DHCP discrepancy remains unexplained.

### Phase 10 — Houston Guest isolation

Before filtering, HOU-GUEST-PC1 renewed 10.10.0.10/25 with gateway 10.10.0.1 and DNS 10.10.1.67. ICMP replies confirmed reachability to Houston IT (10.10.0.130, 3/4), Houston HR (10.10.1.2, 3/4), HOU-SW1 management (10.10.1.82, 2/4) and Dallas IT (10.20.0.130, 4/4). Austin IT (10.30.0.130) and the external test host (198.51.100.1) each returned 4/4 replies. After an initial timeout, DNS resolved hou-srv01.cannon.test to 10.10.1.66.

HOU-R1 confirmed `HOU-GUEST-IN` inbound on Gi0/0.60 (up/up, 10.10.0.1/25) with helper 10.10.1.66. The eight entries allow DHCP and DNS to the designated resolver, deny private destinations and the ISP handoff, then permit remaining Guest traffic. No Guest ACL hits were shown yet. Interface output reported NAT disabled despite earlier NAT statistics listing this subinterface as inside. Verify with live Guest traffic and NAT statistics.

**Houston Guest post-ACL tests** — DHCP renewal returned 10.10.0.10/25, gateway 10.10.0.1 and DNS 10.10.1.67. The gateway returned four destination-host-unreachable messages for each of the five previously reachable internal targets (Houston IT, HR and management, Dallas IT and Austin IT). This confirms loss of ICMP reachability to those targets. HOU-GUEST-PC1 received 4/4 replies from 198.51.100.1. DNS server 10.10.1.67 resolved hou-srv01.cannon.test to 10.10.1.66. HOU-GUEST-IN recorded 2 DHCP permits, 1 UDP DNS permit, 20 denials to 10.0.0.0/8 and 8 final permits. The 20 denials match five internal targets × four probes. NAT statistics listed Gi0/0.60 as inside, and live ICMP entries translated 10.10.0.10 to 203.0.113.1 for 198.51.100.1. This verifies Houston Guest PAT. TCP DNS and the other deny rules had no recorded matches.

**Dallas Guest post-ACL tests** — DAL-GUEST-PC1 renewed 10.20.0.10/25 with gateway 10.20.0.1 and DNS 10.10.1.67. The gateway rejected all 16 ICMP probes to Dallas IT and HR, Houston IT and Austin IT. The external test host 198.51.100.1 returned 4/4 replies (10 ms average). DNS server 10.10.1.67 resolved hou-srv01.cannon.test to 10.10.1.66. DAL-R1 confirmed `DAL-GUEST-IN` inbound on Gi0/0.60 (up/up, 10.20.0.1/25) with helper 10.10.1.66. Counters showed 2 DHCP permits, 1 UDP DNS permit, 16 denials to 10.0.0.0/8 and 4 final permits, consistent with the client tests.

**Austin Guest post-ACL tests** — AUS-GUEST-PC1 renewed 10.30.0.10/25 with gateway 10.30.0.1 and DNS 10.10.1.67. The gateway returned destination-host-unreachable messages for all 20 probes to Austin IT, HR and Finance, Houston IT and Dallas IT. The simulated external host 198.51.100.1 returned 4/4 replies (3 ms average). DNS server 10.10.1.67 resolved hou-srv01.cannon.test to 10.10.1.66. AUS-R1 confirmed `AUS-GUEST-IN` inbound on Gi0/0.60 (up/up, 10.30.0.1/25) with helper 10.10.1.66. Counters recorded 2 DHCP permits, 1 UDP DNS permit, 20 internal denials and 4 final permits. All three sites passed the tested Guest isolation scenarios.

### Phase 10B — HR and Finance baseline

HOU-NOC-PC1 renewed 10.10.0.200/26 via gateway 10.10.0.193. Houston HR (10.10.1.6), Houston Finance (10.10.1.37), Dallas HR (10.20.0.165) and Austin HR (10.30.0.200) each returned 3/4 replies after an initial timeout. Austin Finance (10.30.0.230) also returned 3/4 replies after an initial timeout. All five destinations were reachable by ICMP from NOC. HOU-IT-PC2 renewed 10.10.0.140/26 and received 4/4 replies each from Houston HR, Houston Finance, Dallas HR and Austin HR. Austin Finance also returned 4/4 replies, bringing the authorized IT baseline to 20/20 across all five endpoints.

**Houston NOC ACL verification** — HOU-R1 showed `HOU-NOC-IN` inbound on Gi0/0.40 (up/up, 10.10.0.193/26) with DHCP helper 10.10.1.66. Each of the five HR and Finance subnet denies recorded four matches (20 total). The final permit recorded seven matches. After the ACL was applied, HOU-IT-PC2 again received 4/4 replies from each of the same five endpoints (20/20 total), matching the baseline. The NOC client renewed 10.10.0.200/26 with gateway 10.10.0.193, received 4/4 replies from 198.51.100.1 and resolved hou-srv01.cannon.test to 10.10.1.66 through 10.10.1.67. All three essential service checks passed.

### Phase 10C — HR and Finance separation

Before departmental filtering, Houston HR (10.10.1.6/27) received 4/4 replies from Houston Finance (10.10.1.37) and 4/4 from Austin Finance (10.30.0.230). HOU-FIN-PC1 renewed 10.10.1.37/27 and received 4/4 replies each from Houston HR (10.10.1.6), Dallas HR (10.20.0.165) and Austin HR (10.30.0.200). Together the five baseline tests returned 20/20 replies. HOU-R1 showed both departmental ACLs with the planned subnet denies and final permit. Gi0/0.20 was up/up with HOU-HR-IN inbound and helper 10.10.1.66. Gi0/0.30 was also up/up with HOU-FIN-IN inbound and helper 10.10.1.66. After filtering, HOU-HR-PC1 renewed 10.10.1.6/27. Gateway 10.10.1.1 rejected all four probes each to Houston Finance (10.10.1.37) and Austin Finance (10.30.0.230). The simulated external host 198.51.100.1 returned 4/4 replies and 10.10.1.67 resolved hou-srv01.cannon.test to 10.10.1.66. HOU-FIN-PC1 renewed 10.10.1.37/27. Gateway 10.10.1.33 rejected all 12 probes to Houston, Dallas and Austin HR. The external host 198.51.100.1 returned 4/4 replies, and 10.10.1.67 resolved hou-srv01.cannon.test to 10.10.1.66. HOU-R1 confirmed four matches per protected subnet. HOU-HR-IN recorded 8 denies and 8 permits. HOU-FIN-IN recorded 12 denies and 7 permits. The 20 denies match the client tests. After both Houston departmental ACLs were applied, HOU-IT-PC2 again received four replies from each of the five HR and Finance endpoints (20/20), matching the pre-ACL baseline. **Dallas HR test** — DAL-HR-PC1 renewed 10.20.0.165/27. Austin Finance (10.30.0.230) returned 3/4 replies, so isolation failed. Houston Finance (10.10.1.37) timed out 4/4, but HOU-FIN-IN can block the return traffic. DAL-R1 listed only DAL-GUEST-IN. Gi0/0.20 (10.20.0.161/27) was up/up with no inbound ACL. DAL-HR-IN was absent, leaving HR traffic unfiltered at the Dallas gateway. The follow-up capture confirms DAL-HR-IN inbound on Gi0/0.20 with denies for 10.10.1.32/27 and 10.30.0.224/27 followed by permit ip any any. After testing, DAL-HR-IN reported four deny matches for each Finance subnet (eight total) and eight matches on the final permit. After the fix, the Dallas HR client renewed 10.20.0.165/27 with gateway 10.20.0.161, received 4/4 replies from 198.51.100.1 (14 ms average), and resolved hou-srv01.cannon.test to 10.10.1.66 through 10.10.1.67.

**Austin departmental ACLs** — AUS-HR-IN and AUS-FIN-IN contain the planned subnet denies and final permits. Both subinterfaces were up/up with DHCP helper 10.10.1.66. Gi0/0.20 showed AUS-HR-IN inbound. Gi0/0.30 showed AUS-FIN-IN inbound. AUS-HR-PC1 renewed 10.30.0.200/27. Gateway 10.30.0.193 rejected all eight probes to Houston Finance (10.10.1.37) and Austin Finance (10.30.0.230). The external test host 198.51.100.1 returned 4/4 replies. DNS server 10.10.1.67 resolved hou-srv01.cannon.test to 10.10.1.66. AUS-R1 reported four deny matches per protected subnet. AUS-HR-IN recorded 8 denies and 7 permits. AUS-FIN-IN recorded 12 denies and 7 permits. AUS-FIN-PC1 renewed 10.30.0.230/27. Gateway 10.30.0.225 rejected all 12 probes to HR in Houston, Dallas and Austin. The simulated external host 198.51.100.1 returned 4/4 replies (14 ms average). DNS server 10.10.1.67 resolved hou-srv01.cannon.test to 10.10.1.66. These results complete the Phase 10C departmental tests.

### Phase 10D — Management reachability baseline

HOU-IT-PC2 reached all six VLAN 99 switch addresses (10.10.1.82, 10.10.1.83, 10.20.0.194, 10.20.0.195, 10.30.1.2 and 10.30.1.3). Each first run had two timeouts followed by two replies (12/24 overall). The cause is unconfirmed. The requested HR test sequence returned 4/4 replies each from 10.10.1.82, 10.20.0.194 and 10.30.1.2. The full capture confirms HOU-HR-PC1 as the source of all 12 replies. HOU-R1 showed Gi0/0.99 up/up at 10.10.1.81/28 with no outbound ACL. HOU-MGMT-OUT was initially absent. The follow-up capture confirmed it outbound on Gi0/0.99, permitting Houston IT (10.10.0.128/26), Dallas IT (10.20.0.128/27) and Austin IT (10.30.0.128/26), followed by deny any. Two counter checks showed Houston IT holding at 8 permits while deny any rose from no displayed matches to 8. This matches the planned IT and HR tests. The deny counter does not identify the source. HOU-R1 confirmed the startup configuration save with `[OK]`. The next check showed Houston IT permits rising from 8 to 16 while deny any stayed at 8. No new Houston denial was recorded in this interval. Branch IT permits and authorized post-change client ping results remain unverified. These pings do not verify SSH access.

**Dallas management ACL** — DAL-R1 showed Gi0/0.99 up/up at 10.20.0.193/28 with DAL-MGMT-OUT outbound. The ACL permits Houston IT (10.10.0.128/26), Dallas IT (10.20.0.128/27) and Austin IT (10.30.0.128/26), then denies all other sources. Houston IT stayed at eight permit matches while deny any rose from no displayed matches to four. This is consistent with the four planned Houston HR probes. The deny counter alone does not identify the source.

**Austin management ACL** — AUS-R1 showed Gi0/0.99 up/up at 10.30.1.1/28 with AUS-MGMT-OUT outbound. The three IT permits and final deny match the Dallas policy. Houston IT stayed at eight permit matches while deny any rose to four. All three sites showed both permit and deny matches. The counters alone do not identify the denied source or verify SSH access.

### Phase 10E — SSH administrative access

HOU-R1 confirmed SSHv2, a 60-second authentication timeout and three retries. VTY 0–4 use local login, SSH-only transport and a five-minute idle timeout. No inbound access-class was shown on these lines. The VLAN 99 outbound ACL does not restrict sessions terminating on the router itself.

HOU-SW1 confirmed SSHv2 with a 60-second authentication timeout and three retries. VTY 0–4 and 5–15 both use local login, SSH-only transport and a five-minute idle timeout. Neither group showed an inbound access-class.

HOU-R1 now shows `access-class 10 in` on VTY 0–4 with local authentication, SSH-only transport and the five-minute idle timeout intact. Standard ACL 10 permits 10.10.0.128/26, 10.20.0.128/27 and 10.30.0.128/26, then denies all other sources. HOU-SW1 confirmed the same three IT permits and final deny in ACL 10. Both VTY ranges (0–4 and 5–15) show `access-class 10 in`, `login local`, `transport input ssh` and `exec-timeout 5 0`. HOU-IT-PC2 successfully authenticated to 10.10.1.81 over SSH, reached the HOU-R1 privileged prompt and exited normally. Earlier switch-originated attempts were refused. HOU-HR-PC1 received a connection refusal before authentication when attempting SSH to HOU-R1 (10.10.1.81). The same client received destination-host-unreachable responses for all probes to HOU-SW1, HOU-SW2, DAL-SW1 and AUS-SW1. HOU-IT-PC2 successfully authenticated to HOU-SW1 (10.10.1.82) over SSH and reached the privileged EXEC prompt. HOU-HR-PC1 timed out before authentication when attempting SSH to HOU-SW1 (10.10.1.82). This confirms the end-to-end restriction. The VLAN 99 ACL may have blocked the connection before it reached the switch VTY filter.

**DAL-SW1** — ACL 10 lists the three IT subnet permits once each, followed by deny any. VTY 0–4 and 5–15 both show inbound access-class 10, local login, SSH-only transport and a five-minute idle timeout. DAL-IT-PC2 authenticated to 10.20.0.194 and reached the DAL-SW1 privileged EXEC prompt.

**DAL-R1** — ACL 10 contains the three IT permits and final deny, and applies inbound on both VTY ranges. Lines 0–4 show local authentication, SSH-only transport and a five-minute timeout. After correction, VTY 5–15 match VTY 0–4. Both ranges show `access-class 10 in`, `exec-timeout 5 0`, `login local` and `transport input ssh`. DAL-IT-PC2 (10.20.0.133) authenticated over SSH to DAL-R1 (10.20.0.193), reached the privileged EXEC prompt and exited normally. DAL-HR-PC1 (10.20.0.165) received a connection refusal from 10.20.0.193 before authentication. DAL-HR-PC1 timed out before authentication when connecting to DAL-SW1 (10.20.0.194). The timeout alone cannot distinguish VLAN 99 filtering from a switch-side restriction or connectivity issue. The successful IT login confirms SSH availability to Dallas IT. Startup configuration saves remain unverified.

**DAL-SW2** — ACL 10 permits the three IT subnets and denies other sources. VTY 0–4 and 5–15 both show inbound access-class 10, local login, SSH-only transport and a five-minute idle timeout. The visible save preceded these edits. DAL-IT-PC2 (10.20.0.133) authenticated over SSH to DAL-SW2 (10.20.0.195), reached the privileged EXEC prompt and exited normally. DAL-HR-PC1 (10.20.0.165) timed out before authentication to DAL-SW2. Dallas IT logged in to all three Dallas devices while HR could not establish SSH to any of them. The switch timeouts do not isolate the enforcing ACL. The DAL-SW2 post-change save remains unverified.

**HOU-SW2** — HOU-IT-PC2 authenticated to 10.10.1.83 over SSH after two rejected attempts, reached the privileged EXEC prompt and exited normally. Earlier output in the same window showed 10.10.0.140 with a /28 mask and 0.0.0.0 gateway. HOU-HR-PC1 timed out before authentication to 10.10.1.83. The VLAN 99 filter may have blocked SSH before it reached the switch. HOU-SW2 confirmed the three IT subnet permits followed by deny any in ACL 10. VTY 0–4 and 5–15 both show inbound access-class 10, local login, SSH-only transport and a five-minute idle timeout. The Houston IT permit showed four matches and the deny showed none. The post-change save and current IT client IP settings remain unverified.

**AUS-R1, AUS-SW1 and AUS-SW2** — On each device, ACL 10 permits the Houston, Dallas and Austin IT subnets followed by deny any. Both VTY ranges (0–4 and 5–15) show inbound access-class 10, local login, SSH-only transport and a five-minute idle timeout. AUS-IT-PC2 (10.30.0.140) authenticated to 10.30.1.1 and reached the AUS-R1 privileged prompt. Three subsequent SSH attempts originated from the router CLI and were refused. AUS-IT-PC2 also opened separate SSH sessions from its PC prompt to AUS-SW1 (10.30.1.2) and AUS-SW2 (10.30.1.3), reaching both privileged prompts. IT SSH access is confirmed on all nine devices. AUS-HR-PC1 (10.30.0.200) received a refusal from AUS-R1 and timed out on both Austin switches before authentication. DNS resolved hou-srv01.cannon.test to 10.10.1.66 and all four pings to 198.51.100.1 succeeded. All nine devices passed the local IT and HR SSH tests. Post-change saves remain unverified.

### Phase 11 — HOU-SW1 baseline before port hardening

Fa0/1–6 are connected to IT, HR, Finance, NOC, server and guest endpoints on VLANs 10–60 respectively. Po1 is an active LACP trunk with Fa0/23 and Fa0/24 bundled. VLAN 999 (PARKING_LOT) exists and has no assigned ports. Fa0/7–22 and Gi0/2 belong to VLAN 1. Po1 and Gi0/1 are trunking with 802.1Q and native VLAN 1. Both forward VLANs 10, 20, 30, 40, 50, 60 and 99. VLAN 999 is excluded. The full interface listing confirmed Fa0/7–22 and Gi0/2 were disconnected in VLAN 1.

### Phase 11A — HOU-SW1 port security

Fa0/1–6 each showed a one-address limit, shutdown on violation, zero learned addresses and zero violations. Fa0/1 was secure-up. After endpoint traffic, `show port-security address` listed six SecureSticky entries, one on each of Fa0/1–6 in VLANs 10, 20, 30, 40, 50 and 60 respectively. 

### Phase 11B — HOU-SW1 unused ports

`show vlan brief` and `show interfaces status` confirmed that all 17 unused ports (Fa0/7–22 and Gi0/2) were disabled in VLAN 999 (PARKING_LOT). VLAN 1 had no listed access ports. Fa0/1–6, Po1, Fa0/23–24 and Gi0/1 remained connected.

HOU-SW1 saved its running configuration to startup configuration successfully. Before a violation was observed, Fa0/6 showed Secure-up on VLAN 60 with one sticky address, a one-address maximum, shutdown mode and zero violations.

### Phase 11E — HOU-SW1 port security violation

On VLAN 60, Fa0/6 had learned the authorized guest MAC `0001.639C.3D37`. Traffic from `00D0.BA06.2712` triggered a port security violation. The switch logged `psecure-violation` and placed Fa0/6 in the err-disabled state. `show port-security interface fa0/6` confirmed `Secure-shutdown`, one sticky address and one violation.

### Phase 11F — HOU-SW1 guest port recovery

After `shutdown` and `no shutdown`, Fa0/6 returned to `Secure-up` with port security enabled and the violation counter at zero. The original guest MAC `0001.639C.3D37` appeared as SecureSticky on VLAN 60. All six access ports retained one sticky entry each. HOU-GUEST-PC1 renewed its DHCP lease (10.10.0.10/25, gateway 10.10.0.1, DNS 10.10.1.67). The first ping to 198.51.100.1 timed out and the next three received replies. The repeat test to 198.51.100.1 received all four replies (0% loss). For all four probes to HOU-SW1 (10.10.1.82), the guest gateway 10.10.0.1 returned “Destination host unreachable.” The recovered guest PC reached the simulated internet while the switch management address remained unreachable by ping.

### Phase 11G — HOU-SW2 baseline

Po1 was active with Fa0/23 and Fa0/24 bundled via LACP. Fa0/1–6 belonged to VLANs 10, 20, 30, 40, 50 and 60 respectively. Fa0/7–22 and Gi0/1–2 belonged to VLAN 1. VLAN 999 had no listed ports. `show port-security` returned no entries. Fa0/1–6 were connected and all 18 ports in VLAN 1 showed `notconnect`. Po1 was the only listed 802.1Q trunk, with native VLAN 1 and VLANs 10, 20, 30, 40, 50, 60 and 99 allowed and active. The spanning-tree forwarding list was outside the capture.

After hardening, Fa0/1–6 each showed one SecureSticky address, a limit of one, shutdown enforcement and zero violations. All 18 unused ports (Fa0/7–22 and Gi0/1–2) were disabled in VLAN 999. VLAN 1 had no listed access ports. All six endpoints remained connected. The trunk remained active as `Po1(SU)` with both LACP members bundled, `Fa0/23(P)` and `Fa0/24(P)`. HOU-SW2 confirmed the startup configuration save with `[OK]`.

### Phase 11H — DAL-SW1 baseline

Fa0/1, Fa0/2 and Fa0/6 were assigned to IT (10), HR (20) and Guest (60), respectively. Fa0/3–5, Fa0/7–22 and Gi0/2 were in VLAN 1. VLAN 999 had no listed members. LACP showed `Po1(SU)` with `Fa0/23(P)` and `Fa0/24(P)`. `show port-security` returned no entries. Fa0/1, Fa0/2 and Fa0/6 were connected. All 20 VLAN 1 access ports showed `notconnect`. Both Po1 and Gi0/1 (DAL-R1) were 802.1Q trunks with native VLAN 1, forwarding VLANs 10, 20, 60 and 99.

After configuration, only Fa0/6 (Guest) showed a SecureSticky entry. Fa0/1 and Fa0/2 were connected but had no sticky entries in the table. All 20 unused ports (Fa0/3–5, Fa0/7–22 and Gi0/2) were disabled in VLAN 999. Gi0/1 remained connected as a trunk to DAL-R1 and Po1(SU) retained both LACP members. Fa0/1 and Fa0/2 were Secure-up with zero learned addresses and zero violations. DAL-SW1 learned the previously observed DAL-IT-PC2 MAC on Po1 in VLAN 10, despite the Fa0/1 description. The follow-up check confirmed one SecureSticky address on each of Fa0/1 (IT), Fa0/2 (HR) and Fa0/6 (Guest). All three ports showed a one-address maximum, shutdown enforcement and zero violations. Endpoint labels still need to be matched against workstation MAC addresses before renaming ports.

### Phase 11I — DAL-SW2 baseline

Fa0/1 (IT), Fa0/2 (HR) and Fa0/6 (Guest) were connected. All 21 unused ports (Fa0/3–5, Fa0/7–22 and Gi0/1–2) showed `notconnect` in VLAN 1. Po1 was the only 802.1Q trunk and forwarded VLANs 10, 20, 60 and 99 with native VLAN 1. Fa0/23–24 were bundled via LACP. VLAN 999 was empty and port security showed no entries. No endpoint addresses appeared on the local access ports in the baseline MAC table.

After hardening, Fa0/1, Fa0/2 and Fa0/6 each showed one SecureSticky address, a one-address maximum, shutdown enforcement and zero violations. The Fa0/1 address matched DAL-IT-PC2, previously seen via Po1 on DAL-SW1. All 21 unused ports were disabled in VLAN 999. Po1(SU) remained connected with Fa0/23(P) and Fa0/24(P) bundled.

### Phase 11J — AUS-SW1 baseline

Fa0/1, Fa0/2, Fa0/3 and Fa0/6 were assigned to IT (10), HR (20), Finance (30) and Guest (60), respectively. VLAN 1 listed 19 ports (Fa0/4–5, Fa0/7–22 and Gi0/2). VLAN 999 had no listed ports. Po1(SU) showed both LACP members bundled on Fa0/23–24. `show port-security` returned no entries. All four endpoint ports were connected and all 19 VLAN 1 ports showed `notconnect`. Po1 and Gi0/1 (AUS-R1) were 802.1Q trunks with native VLAN 1, forwarding VLANs 10, 20, 30, 60 and 99.

The initial post-change check showed a one-address limit, shutdown enforcement, zero learned addresses and zero violations on Fa0/1–3 and Fa0/6. Fa0/4–5 and Fa0/7–20 were disabled in VLAN 999. Po1 remained connected. The follow-up check confirmed one SecureSticky address on each of Fa0/1–3 and Fa0/6, with zero violations. All 19 unused ports (Fa0/4–5, Fa0/7–22 and Gi0/2) were disabled in VLAN 999. Gi0/1 remained connected as a trunk to AUS-R1 and Po1(SU) retained both LACP members, Fa0/23(P) and Fa0/24(P).

### Phase 11K — AUS-SW2 baseline

Fa0/1–3 and Fa0/6 were connected in VLANs 10, 20, 30 and 60 respectively. All 20 unused ports (Fa0/4–5, Fa0/7–22 and Gi0/1–2) showed `notconnect` in VLAN 1. Po1 was the only 802.1Q trunk, forwarding VLANs 10, 20, 30, 60 and 99 with native VLAN 1. Both LACP members (Fa0/23–24) were bundled. VLAN 999 was empty and `show port-security` returned no entries.

After hardening, Fa0/1–3 and Fa0/6 each showed one SecureSticky address, a one-address maximum, shutdown enforcement and zero violations. All 20 unused ports (Fa0/4–5, Fa0/7–22 and Gi0/1–2) were disabled in VLAN 999. Po1(SU) retained both LACP members, Fa0/23(P) and Fa0/24(P), and forwarded VLANs 10, 20, 30, 60 and 99.

### Phase 11 — Six-switch verification

| Switch | Ports with one sticky MAC | Disabled ports in VLAN 999 |
|---|---:|---:|
| HOU-SW1 | 6 | 17 |
| HOU-SW2 | 6 | 18 |
| DAL-SW1 | 3 | 20 |
| DAL-SW2 | 3 | 21 |
| AUS-SW1 | 4 | 19 |
| AUS-SW2 | 4 | 20 |
| **Total** | **26** | **115** |

The 26 endpoint ports, 115 disabled ports, 12 physical LACP member ports and three router uplinks account for all 156 physical switch ports. All three inter-switch bundles were operational. The violation and recovery test covered HOU-SW1 Fa0/6 only.

The screenshots confirm startup saves on both Houston switches. Dallas and Austin saves remain unverified. On AUS-SW2, the running configuration shows PortFast and BPDU Guard on Fa0/3 and Fa0/6. A cropped block also shows both commands and matches the sticky MAC previously recorded on Fa0/2. Fa0/1 was forwarding in VLAN 10 with PortFast active. BPDU Guard on Fa0/1 and per-port checks on the other five switches remain unverified.

### Phase 12 — AUS-SW2 baseline

The switch recognized both status commands. DHCP snooping was globally disabled with no configured VLANs and Option 82 insertion enabled. Dynamic ARP Inspection had no active or enabled VLANs. Enforcement has not been tested.

Packet Tracer rejected `ip dhcp snooping trust` under Port-channel1 on AUS-SW2. The subsequent status check still showed snooping disabled and no trusted interfaces listed. AUS-SW2 accepted `ip dhcp snooping trust` on Fa0/23–24. Both interfaces showed trusted with unlimited rate limits, and Po1(SU) retained both LACP members. Global snooping remained disabled with no VLANs configured. 

### Phase 12B — VLAN 10 DHCP renewal test

AUS-IT-PC2 matched the sticky MAC on AUS-SW2 Fa0/1. It received four ping replies from 198.51.100.1 before releasing its lease. Renewal failed and the IPv4 address and gateway remained 0.0.0.0. A later renewal succeeded with 10.30.0.149/26, gateway 10.30.0.129 and DNS 10.10.1.67. All four pings to 198.51.100.1 succeeded after renewal. 

### Phase 12C — Rollback verification

After `no ip dhcp snooping`, AUS-SW2 reported global snooping disabled, VLAN 10 still configured and Option 82 insertion disabled. Fa0/23 and Fa0/24 showed trusted while Po1 showed untrusted. Fa0/1 remained secure-up with zero violations. The binding count was zero before and after rollback. A DHCP trace is needed to determine whether the switch discarded a server reply.

### Phase 12D — AUS-SW1 VLAN 10 binding

With snooping enabled on VLAN 10, Gi0/1 trusted and Option 82 insertion disabled, AUS-SW1 learned 10.30.0.150 on Fa0/1. The MAC matched the earlier sticky entry. The lease column displayed 0 seconds. AUS-IT-PC1 matched the Fa0/1 binding by MAC and IP (10.30.0.150/26), although the port description named AUS-IT-PC2. The client reported DHCP server 10.10.1.66. Both the gateway (10.30.0.129) and simulated internet target (198.51.100.1) returned four of four replies. DNS at 10.10.1.67 resolved hou-srv01.cannon.test to 10.10.1.66. Four consecutive checks on AUS-SW1 each showed only the 10.30.0.150 binding on Fa0/1, with a displayed lease of 0 seconds. No downstream binding appeared. 

### Phase 12E — Downstream VLAN 10 visibility

AUS-SW1 learned the AUS-IT-PC2 MAC (0001.96A4.AE6D) dynamically on Po1 in VLAN 10. The snooping table still listed only AUS-IT-PC1 on Fa0/1. MAC learning confirms Layer 2 traffic from PC2 but does not establish whether DHCP renewal succeeded. AUS-IT-PC2 subsequently renewed 10.30.0.149/26 from 10.10.1.66 with gateway 10.30.0.129 and DNS 10.10.1.67. All four post-renewal pings to 198.51.100.1 succeeded. Two post-renewal checks on AUS-SW1 still showed only 10.30.0.150 on Fa0/1. PC2 retained connectivity, but its 10.30.0.149 binding was absent. The cause remains undetermined. Keep Dynamic ARP Inspection disabled pending a trace of a fresh DHCP exchange.

### Phase 12F — Partial DHCP trace

The visible events at 0.666–0.671 seconds show DHCP traffic from AUS-IT-PC2 through AUS-SW2, AUS-SW1, AUS-R1 and HOU-R1 to HOU-SW1. The next capture showed DHCP arrivals from HOU-SW1 at HOU-SRV01 at 0.672 and 0.674 seconds. The inbound PDU at HOU-SRV01 displayed source 10.30.0.129 (Austin VLAN 10 gateway), destination 10.10.1.66 and UDP ports 68 to 67. The relay agent field was 10.30.0.129. Both the client hardware address and client identifier matched AUS-IT-PC2 (0001.96A4.AE6D), confirming delivery of its relayed packet to Houston. Layer 7 identified a DHCP Discover from AUS-IT-PC2. HOU-SRV01 found no existing server lease for the client and located an available pool address. The trace has not yet confirmed an Offer, Request or ACK for this exchange.

A later client check showed two completed renewals on AUS-IT-PC2 with 10.30.0.147/26, gateway 10.30.0.129, DHCP server 10.10.1.66 and DNS 10.10.1.67. All four pings to 198.51.100.1 succeeded. The follow-up AUS-SW1 table still listed only PC1 (10.30.0.150 on Fa0/1). No entry appeared for PC2 (0001.96A4.AE6D, 10.30.0.147). Client connectivity recovered, but downstream binding coverage remains incomplete.

AUS-SW1 exposed global DHCP snooping options but rejected `ip ?` in Port-channel1 configuration mode. This confirms a CLI limitation in the lab, not the cause of the missing binding. The upstream trust point on AUS-SW1 remains Gi0/1 toward the router.

### Phase 12H — Austin DHCP snooping expansion

AUS-SW1 reported DHCP snooping enabled on VLANs 10, 20, 30 and 60. Gi0/1 was trusted, Fa0/1 and Po1 were untrusted, and Option 82 insertion remained disabled. 

### Phase 12I — Austin binding verification

AUS-SW1 listed four local bindings. Each lease displayed 0 seconds. No downstream bindings appeared on Po1.

| VLAN | Interface | IPv4 address |
|---|---|---|
| 10 IT | Fa0/1 | 10.30.0.150 |
| 20 HR | Fa0/2 | 10.30.0.200 |
| 30 Finance | Fa0/3 | 10.30.0.230 |
| 60 Guest | Fa0/6 | 10.30.0.10 |

The operator confirmed successful renewals and pings to 198.51.100.1 on all six HR, Finance and Guest PCs. Together with both IT clients, all eight Austin PCs passed connectivity checks. Only the four local bindings were visible on AUS-SW1.

### Phase 12J — Isolated DHCP test setup

AUS-ROGUE-DHCP and AUS-TEST-PC were cabled to AUS-SW1 with both links down. AUS-SW1 reported both Fa0/4 and Fa0/5 up as the only access ports in VLAN 70 (DHCP-TEST). Both Po1 and Gi0/1 excluded VLAN 70. Snooping remained enabled only on VLANs 10, 20, 30 and 60. 

### Phase 12K — Initial VLAN 70 baseline

AUS-TEST-PC reported 0.0.0.0 and DHCP renewal failed. All four pings to 192.168.70.2 timed out while the client lacked an IPv4 address. A subsequent ping from AUS-TEST-PC to 192.168.70.2 returned all four replies, confirming local reachability. No successful DHCP lease was shown. The DHCP service was on. DHCP-Test covered 192.168.70.100–109/24. The default serverPool started at the network address 192.168.70.0 with 512 users, overlapping the test range and exceeding the subnet capacity. Follow-up screenshots confirmed a static server address of 192.168.70.2/24 and DHCP enabled on FastEthernet0 with only serverPool (192.168.70.100–109/24). The client still reported DHCP failures. The overlap is resolved, but the cause of the failed lease remains unconfirmed. AUS-SW1 confirmed Fa0/4 and Fa0/5 were both operationally static access ports in VLAN 70. Snooping remained limited to VLANs 10, 20, 30 and 60. The port security summary listed only Fa0/1–3 and Fa0/6, each with zero violations. Neither test port appeared in the summary. The AUS-SW1 Layer 2 trace showed the client DHCP Discover arriving on Fa0/5 and being dropped by DHCP snooping because the simulator found no functional trusted port. VLAN 70 was excluded from the snooping list and both trunks. This explains the failed baseline for this attempt. It does not demonstrate blocking a server Offer.

The next client check showed an autoconfiguration address of 169.254.0.1/16 and listed 169.254.66.112 as the DHCP server instead of the expected 192.168.70.2. No valid test lease was observed. The server then reported 169.254.66.112/16 on FastEthernet0, matching the client’s DHCP server field. Its active address was outside the 192.168.70.0/24 test pool subnet. AUS-TEST-PC subsequently obtained 192.168.70.100/24 from 192.168.70.2. This confirms the client baseline. AUS-SW1 confirmed snooping on VLAN 70 with Fa0/4 trusted and Fa0/5 untrusted. The Fa0/5 binding matched the test PC MAC but listed 169.254.0.1 (86400 seconds), while the client reported 192.168.70.100. The next table showed a valid VLAN 70 binding for the same client MAC on Fa0/5 at 192.168.70.101 with an 86,400-second lease. The four department bindings remained present. 

### Phase 12M — VLAN 70 enforcement test

AUS-TEST-PC released its lease, reported DHCP request failures and showed 0.0.0.0 on FastEthernet0. The client result alone cannot distinguish a dropped Discover from a blocked Offer. After trust was removed from Fa0/4, AUS-SW1 showed Fa0/4 and Fa0/5 untrusted, Gi0/1 trusted and snooping enabled on VLANs 10, 20, 30, 60 and 70. The binding count fell from five to four after the lease release and failed renewal. The four department entries remained and VLAN 70 had no replacement binding.

### Phase 12N — Packet-level result

After Fa0/4 trust was removed, Packet Tracer reported that AUS-SW1 dropped the DHCP Discover from AUS-TEST-PC on Fa0/5 because it found no functional trusted port for that exchange. VLAN 70 was isolated from the trusted Gi0/1 uplink. The Discover never reached the test server, so this trace confirms a client Discover drop only. Blocking a server Offer remains untested.

### Phase 12O — Austin test cleanup

Fa0/4 and Fa0/5 returned to VLAN 999, disabled and untrusted. All 19 unused ports were disabled. Snooping remained enabled on VLANs 10, 20, 30 and 60 with Gi0/1 trusted and four local bindings retained. Po1 and Gi0/1 remained connected. VLAN 70 was absent from the snooping list. The cropped VLAN database output did not confirm deletion of VLAN 70.

### Phase 12P — Dallas DHCP snooping baseline

DAL-SW1 listed no snooping VLANs, no trusted interfaces and zero bindings. Option 82 insertion was enabled. Gi0/1 and Po1 forwarded VLANs 10, 20, 60 and 99. Po1(SU) had Fa0/23 and Fa0/24 bundled via LACP. Local access ports were Fa0/1 (IT), Fa0/2 (HR) and Fa0/6 (Guest).

### Phase 12Q — Dallas snooping verification

DAL-SW1 showed snooping enabled on VLANs 10, 20 and 60 with Option 82 insertion disabled. Gi0/1 was trusted. Fa0/1, Fa0/2, Fa0/6 and Po1 were untrusted. The three local bindings were 10.20.0.133 (Fa0/1), 10.20.0.165 (Fa0/2) and 10.20.0.10 (Fa0/6). All displayed zero lease seconds. No Po1 binding was listed. DAL-GUEST-PC2 on DAL-SW2 Fa0/6 renewed 10.20.0.11/25 from 10.10.1.66 with gateway 10.20.0.1 and DNS 10.10.1.67. All four pings to 198.51.100.1 succeeded after renewal. DAL-HR-PC2 renewed 10.20.0.166/27 with gateway 10.20.0.161 and DNS 10.10.1.67. Both the gateway and 198.51.100.1 returned four of four replies after renewal. DAL-IT-PC2 renewed 10.20.0.132/27, distinct from the 10.20.0.133 binding on DAL-SW1 Fa0/1. Both 10.20.0.129 and 198.51.100.1 returned four of four replies. All three downstream Dallas PCs passed DHCP renewal and simulated internet tests. Downstream binding coverage remains unverified.

DAL-SW2 logged Po1 going down and back up. A subsequent trunk snapshot listed VLANs 10, 20, 60 and 99 as allowed and active but none forwarding and unpruned. DHCP snooping was disabled on DAL-SW2 and all three secured ports showed zero violations. A follow-up check showed Po1 forwarding VLANs 10, 20, 60 and 99 again, with Fa0/23(P) and Fa0/24(P) bundled in Po1(SU). The earlier empty forwarding list was temporary. The cause of the earlier workstation failures remains unconfirmed.

### Phase 12R — Houston DHCP snooping baseline

HOU-SW1 showed Fa0/5 (HOU-SRV01) connected in VLAN 50, Po1(SU) with Fa0/23(P) and Fa0/24(P) bundled via LACP, and zero DHCP snooping bindings. DHCP snooping was disabled globally with no VLANs configured and Option 82 insertion enabled. Po1 and Gi0/1 were 802.1Q trunks using native VLAN 1 and forwarding VLANs 10, 20, 30, 40, 50, 60 and 99.

### Phase 12S — Houston VLAN 10 pilot

HOU-SW1 reported DHCP snooping enabled on VLAN 10 only, with Option 82 insertion disabled and Fa0/5 and Gi0/1 trusted. The sole binding was 10.10.0.141 on Fa0/1, matching the earlier sticky MAC. The lease column displayed zero seconds. No downstream binding appeared. HOU-IT-PC1 renewed 10.10.0.141/26, matching the Fa0/1 binding. After renewal, the gateway (10.10.0.129), DHCP server (10.10.1.66) and simulated internet target (198.51.100.1) each returned four of four replies. HOU-IT-PC2 renewed 10.10.0.140/26 and received four of four replies from each of the same three targets. Both Houston IT clients passed connectivity tests. The follow-up HOU-SW1 table still listed only 10.10.0.141 on Fa0/1. PC2 (10.10.0.140) had no visible binding. Snooping remained enabled on VLAN 10 only, with Po1 and Fa0/1 untrusted.

### Phase 12T — Houston workstation VLAN expansion

HOU-SW1 confirmed DHCP snooping on VLANs 10, 20, 30, 40 and 60. Fa0/5 and Gi0/1 remained trusted, Fa0/1 and Po1 were untrusted, and Option 82 insertion remained disabled. 

### Phase 12U — Houston binding verification

HOU-SW1 listed all five local workstation bindings. Each lease displayed zero seconds. No Po1 entry appeared. Client renewal and ping results for the eight HR, Finance, NOC and Guest PCs remain unconfirmed.

| VLAN | Interface | IPv4 address |
|---|---|---|
| 10 IT | Fa0/1 | 10.10.0.141 |
| 20 HR | Fa0/2 | 10.10.1.5 |
| 30 Finance | Fa0/3 | 10.10.1.37 |
| 40 NOC | Fa0/4 | 10.10.0.200 |
| 60 Guest | Fa0/6 | 10.10.0.10 | This test does not establish why renewal failed on AUS-SW2.


| Hostname | IPv4 address |
|---|---|
| hou-srv01.cannon.test | 10.10.1.66 |
| hou-srv02.cannon.test | 10.10.1.67 |
| hou-r1.cannon.test | 10.10.1.81 |
| dal-r1.cannon.test | 10.20.0.193 |
| aus-r1.cannon.test | 10.30.1.1 |

## Validation plan

| Test | Expected result | Evidence to capture |
|---|---|---|
| Houston–Dallas link down | Dallas reaches Houston through Austin after convergence | Before and after traceroutes, OSPF neighbors and lost pings |
| One EtherChannel member down | The remaining member carries traffic | `show etherchannel summary` and cross-switch pings |
| Guest attempts management access | Guest fails while authorized IT succeeds, including during failover | SSH results and ACL counter changes |
| Branch traffic exits Houston | A client reaches the simulated external host | Client test and `show ip nat translations` |
