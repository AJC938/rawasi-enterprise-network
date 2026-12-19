# Rawasi Industries – Enterprise Multi-Site Network

A Cisco Packet Tracer project that designs, builds and tests the network of a fictional Saudi manufacturer, **Rawasi Industries (شركة رواسي للصناعات)**. It has three sites (Jeddah HQ, a Riyadh branch and a Yanbu plant), two ISPs, and an isolated industrial (OT) zone behind a firewall.

> Built and tested in **Cisco Packet Tracer 9.0.1**. Open [`packet-tracer/Rawasi_Industries_Network.pkt`](packet-tracer/Rawasi_Industries_Network.pkt).
> Designed by **Abdullah Almutairi**, Electrical & Computer Engineering, King Abdulaziz University.

![Topology](images/topology.png)

<details>
<summary>Topology with port labels</summary>

![Topology with port labels](images/topology-port-labels.jpg)
</details>

---

## 1. What this project shows

| Area | What was built |
|---|---|
| Campus LAN (Jeddah HQ) | Collapsed-core design: two Layer 3 core switches and four access switches. 8 VLANs, LACP EtherChannel, Rapid-PVST+ |
| Gateway redundancy | HSRPv2 with **load sharing**: CORE1 is active for VLANs 10/20/30, CORE2 is active for 40/50/60/100 |
| Routing | Multi-area **OSPF** (Area 0 HQ, Area 20 Riyadh, Area 30 Yanbu) with route summarization at the ABR |
| Site-to-site WAN | **GRE tunnels** from each branch to HQ over the internet |
| Internet edge | **eBGP** to two ISPs (AS 65001, AS 65002) and a provider-independent prefix, NAT/PAT and static NAT for the web server |
| Services | Central DHCP (relayed from the cores), DNS, Syslog, NTP, AAA server, web server |
| Security | DHCP Snooping, Port Security, guest isolation ACL, SSH v2, management ACL on VTY lines, login banner |
| Industrial (OT) security | Yanbu PLC, HMI and Historian sit behind an **ASA firewall**. Only engineering VLANs can reach them (Purdue model, IT/OT segmentation) |

---

## 2. Sites and addressing

| Site | Summary range | OSPF area | Edge device |
|---|---|---|---|
| Jeddah HQ | 10.10.0.0/16 | Area 0 | JED-EDGE-R1 |
| Riyadh Branch | 10.20.0.0/16 | Area 20 | RUH-RTR1 |
| Yanbu Plant | 10.30.0.0/16 | Area 30 | YNB-RTR1 + YNB-FW1 |
| Public (Rawasi PI) | 192.0.2.64/28 | – | announced by BGP |

Documentation ranges (RFC 5737) are used for all public addresses.

### 2.1 Jeddah HQ VLANs

| VLAN | Name | Subnet | Virtual gateway (HSRP) | HSRP active |
|---|---|---|---|---|
| 10 | MGMT | 10.10.10.0/24 | 10.10.10.1 | CORE1 |
| 20 | IT | 10.10.20.0/24 | 10.10.20.1 | CORE1 |
| 30 | HR-FIN | 10.10.30.0/24 | 10.10.30.1 | CORE1 |
| 40 | ENG | 10.10.40.0/24 | 10.10.40.1 | CORE2 |
| 50 | WIFI-STAFF | 10.10.50.0/24 | 10.10.50.1 | CORE2 |
| 60 | WIFI-GUEST | 10.10.60.0/24 | 10.10.60.1 | CORE2 |
| 100 | SERVERS | 10.10.100.0/24 | 10.10.100.1 | CORE2 |
| 999 | BLACKHOLE | – (unused ports and native VLAN) | – | – |

CORE1 uses `.2` and CORE2 uses `.3` in every VLAN. Clients get addresses from `.50` upward by DHCP.

### 2.2 Riyadh and Yanbu VLANs

| Site | VLAN | Name | Subnet | Gateway |
|---|---|---|---|---|
| Riyadh | 10 | MGMT | 10.20.10.0/24 | 10.20.10.1 |
| Riyadh | 50 | WIFI-STAFF | 10.20.50.0/24 | 10.20.50.1 |
| Riyadh | 70 | SALES | 10.20.70.0/24 | 10.20.70.1 |
| Yanbu | 10 | MGMT | 10.30.10.0/24 | 10.30.10.1 |
| Yanbu | 40 | PLANT-ENG | 10.30.40.0/24 | 10.30.40.1 |
| Yanbu OT | 200 | OT-CONTROL | 10.30.200.0/24 | 10.30.200.1 (firewall) |

Branch routers do router-on-a-stick and run their own DHCP pools.

### 2.3 Servers and key hosts

| Device | IP | Role |
|---|---|---|
| JED-DNS-DHCP | 10.10.100.10 | DHCP for all HQ VLANs, DNS for `rawasi.local` |
| JED-AAA | 10.10.100.11 | AAA / RADIUS server |
| JED-SYSLOG-NTP | 10.10.100.12 | Syslog and NTP for all network devices |
| JED-WEB | 10.10.100.13 | Web server, published as **192.0.2.66** by static NAT |
| JED-WLC1 | 10.10.10.20 | Wireless LAN controller |
| YNB-PLC1 | 10.30.200.10 | PLC (OT) |
| YNB-HMI1 | 10.30.200.20 | HMI (OT) |
| YNB-HISTORIAN | 10.30.200.30 | Data historian (OT) |
| INTERNET-SRV | 192.0.2.130 | Test server on the internet |

### 2.4 Point-to-point links and loopbacks

| Link | Subnet | Addresses |
|---|---|---|
| EDGE – CORE1 | 10.255.1.0/30 | .1 / .2 |
| EDGE – CORE2 | 10.255.1.4/30 | .5 / .6 |
| YNB-RTR1 – YNB-FW1 | 10.255.1.8/30 | .9 / .10 |
| GRE Tunnel0 (HQ – Riyadh) | 10.255.2.0/30 | .1 / .2 |
| GRE Tunnel1 (HQ – Yanbu) | 10.255.2.4/30 | .5 / .6 |
| EDGE – ISP-A | 203.0.113.0/30 | .2 / .1 |
| EDGE – ISP-B (serial) | 198.51.100.0/30 | .2 / .1 |
| RUH-RTR1 – ISP-A | 203.0.113.4/30 | .6 / .5 |
| YNB-RTR1 – ISP-A | 203.0.113.8/30 | .10 / .9 |
| Loopbacks (router IDs) | 10.255.255.0/24 | EDGE .1, CORE1 .2, CORE2 .3, RUH .4, YNB .5 |

---

## 3. Protocols in plain words

| Protocol | Why it is here |
|---|---|
| **VLAN / 802.1Q trunks** | Split one physical network into separate departments, so HR traffic and IT traffic do not mix |
| **Rapid-PVST+** | Stops switching loops and recovers fast if a link fails. The root bridge follows the HSRP active switch for each VLAN |
| **LACP EtherChannel** | Two cables between the cores act as one 2 Gbps link. If one cable fails, the link stays up |
| **HSRPv2** | Gives each VLAN one virtual gateway shared by two switches. If one core fails, the other takes over. Load sharing keeps both cores busy |
| **OSPF (multi-area)** | Routers learn every network automatically. Each branch is its own area, and HQ summarizes it as one /16 route |
| **GRE tunnels** | Carry the private 10.x traffic between sites across the public internet |
| **eBGP** | Exchanges routes with the two ISPs and announces Rawasi's own public prefix. ISP-B is the backup path |
| **NAT / PAT** | Many private users share one public IP to reach the internet. Static NAT publishes the web server |
| **DHCP + relay** | PCs get an IP automatically. The cores forward DHCP requests to the central server |
| **DNS / NTP / Syslog** | Name resolution, one time source, and central logging for every device |
| **DHCP Snooping / Port Security** | Block fake DHCP servers and unknown devices on access ports |
| **ACLs** | Guests can reach only the internet. Only the management VLAN can open SSH sessions to devices |
| **ASA firewall** | Protects the OT zone. It allows only the engineering VLANs (ICMP and HTTP) and denies everything else |

---

## 4. Test scenarios and results

Each test was run live in Packet Tracer. The first packets of a ping can time out while ARP resolves, so every test was run twice and the second run is the result.

| # | Scenario | From → To | Expected | Result |
|---|---|---|---|---|
| 1 | DHCP + internet access | JED-IT-PC1 → 192.0.2.130 | Gets 10.10.20.x by DHCP, reaches internet through NAT | ✅ 4/4 |
| 2 | **IT must not reach OT** | JED-IT-PC1 → YNB-PLC1 | Blocked by YNB-FW1 | ✅ Blocked (0/4) |
| 3 | HQ engineers can reach OT | JED-ENG-PC1 → PLC / HMI | Allowed by firewall rule | ✅ 4/4 |
| 4 | Branch to HQ over GRE | RUH-SALES-PC1 → JED-WEB | Path goes through Tunnel0 | ✅ tracert via 10.255.2.1 |
| 5 | Plant engineers | YNB-ENG-PC1 → HQ DNS and PLC | Both allowed | ✅ |
| 6 | HSRP load sharing | CORE2 | Active for 40/50/60/100, Standby for 10/20/30 | ✅ |
| 7 | EtherChannel | CORE2 | Po1 (SU), both ports (P) | ✅ |
| 8 | OSPF | EDGE | 4 FULL neighbors (2 cores + 2 tunnels) | ✅ |
| 9 | BGP | EDGE | Both ISP sessions up, 4 prefixes each | ✅ |
| 10 | Static NAT | EDGE | 192.0.2.66 ↔ 10.10.100.13 | ✅ |
| 11 | Firewall hits | YNB-FW1 | ENG rule counts hits, deny rule counts IT attempts | ✅ |

### Evidence

**Test 1–2: IT PC gets DHCP, reaches the internet, and is blocked from the PLC**
![IT PC](images/test-01-it-pc-dhcp-internet-ot-blocked.png)

**Test 3: Jeddah engineering PC reaches the PLC and HMI through the firewall**
![ENG PC](images/test-02-eng-pc-to-ot-allowed.png)

**Test 4: Riyadh reaches HQ through the GRE tunnel (hop 2 = tunnel end 10.255.2.1)**
![Riyadh](images/test-03-riyadh-to-hq-over-gre.png)

**Test 5: Yanbu engineering PC reaches HQ servers and the local PLC**
![Yanbu](images/test-07-yanbu-eng-to-hq-and-plc.png)

**Tests 6–7: HSRP load sharing, EtherChannel and OSPF on JED-CORE-SW2**
![Core](images/test-04-core2-hsrp-etherchannel-ospf.png)

**Tests 8–10: BGP, OSPF and NAT on JED-EDGE-R1**
![Edge](images/test-05-edge-bgp-ospf-nat.png)

**Test 11: Firewall ACL hit counters on YNB-FW1**
![Firewall](images/test-06-firewall-acl-hits.png)

---

## 5. Problems solved while building

| Problem | Cause | Fix |
|---|---|---|
| Core link came up at 100 Mbps and EtherChannel would not bundle | Speed negotiation mismatch on one member port | Recabled, forced `speed 1000` on both members, re-applied `channel-group 1 mode active` |
| Engineers could not reach the OT zone | The Packet Tracer ISA-3000 is locked in **transparent mode** and will not route between subnets. Its ACL and route were also bound to the wrong interface name (`outside2`) | Replaced it with an **ASA 5506-X** in routed mode, rebuilt the ACLs, added `inspect icmp` |
| CLI hung after a paste | A leading `end` in user mode triggered a DNS lookup | `Ctrl+Shift+6`, then started every paste with `configure terminal` |
| First pings time out | ARP resolution along the path | Expected behaviour. Tests are repeated |

---

## 6. Known limitations (Packet Tracer)

- `prefix-list` and `distribute-list` are not supported for BGP in Packet Tracer, so outbound filtering to the ISPs could not be applied. On real equipment Rawasi should announce only 192.0.2.64/28 so it never becomes a transit AS.
- GRE tunnels are not encrypted. The next step is IPsec over GRE (needs the `securityk9` license).
- Passwords (`enable secret`, local users, RADIUS key) are intentionally **not** stored in this repository or the project file.

## 7. Next steps

- IPsec protection for the GRE tunnels
- Wireless LANs on the WLC (staff and guest SSIDs)
- HSRP failover demo (shut CORE1 and watch CORE2 take over)
- SNMPv3 monitoring

---

## Repository layout

```
├── README.md
├── packet-tracer/Rawasi_Industries_Network.pkt   # the full project
├── configs/                                      # key configuration per device
└── images/                                       # topology and test screenshots
```

## ملخص بالعربي

مشروع شبكة لشركة صناعية سعودية افتراضية (رواسي). فيها ثلاثة مواقع: المقر في جدة، وفرع في الرياض، ومصنع في ينبع. كل الإعدادات انبنت في Cisco Packet Tracer وانختبرت.

مقر جدة فيه VLANs و HSRP لتوزيع الحمل بين سويتشين، و EtherChannel. الربط بين المواقع بـ OSPF متعدد المناطق وأنفاق GRE. الاتصال بمزودين للإنترنت بـ BGP مع NAT. وفيه طبقات حماية: DHCP Snooping و Port Security و SSH و ACLs. منطقة التحكم الصناعي (OT) في ينبع معزولة خلف جدار ناري ASA، وما يوصل لها إلا مهندسين.
