<div align="center">

# OSPF and EIGRP Redistribution with PAT and EtherChannel

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-OSPF-2ea44f)

</div>

---

## Overview

One side of the network runs OSPF, the other side runs EIGRP. A boundary router redistributes in both directions, and an edge router gives everyone access to a web server through PAT.

| Item | Detail |
|---|---|
| **Lab date** | 14 February 2026 |
| **Routing** | OSPF 1 and EIGRP 100, mutual redistribution |
| **LANs** | 192.168.1.0 to 192.168.7.0, with DHCP and one access point |
| **Edge** | PAT overload to the web server 192.168.4.3 |
| **Switching** | EtherChannel between the switches |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
router eigrp 100
 redistribute ospf 1 metric 1000 100 255 1 1500
!
router ospf 1
 redistribute eigrp 100 subnets
!
ip nat inside source list 1 interface FastEthernet0/0 overload
```

## Verification

### Boundary router route table

The boundary router holds OSPF and EIGRP routes side by side.

![Boundary router route table](01-boundary-router-route-table.png)

### OSPF routes

OSPF routes. 4.1.1.0 is reachable over two equal-cost paths.

![OSPF routes](02-ospf-routes.png)

### EIGRP routes

EIGRP routes and the Null0 summaries.

![EIGRP routes](03-eigrp-routes.png)

### Access list matches

ACL 1 selects who gets translated. The counters show real hits from 192.168.5.0 and 192.168.6.0.

![Access list matches](04-access-list-matches.png)

### PAT translations

Ping and web sessions translated to 6.1.1.2.

![PAT translations](05-pat-translations.png)

### NAT statistics

2 dynamic extended translations, 23 hits.

![NAT statistics](06-nat-statistics.png)

### Ping web server

Ping to the web server.

![Ping web server](07-ping-web-server.png)

### Ping web server second client

Ping from another client: 0% loss.

![Ping web server second client](08-ping-web-server-second-client.png)

### Web page

The web page opened through PAT.

![Web page](09-web-page.png)

### Web page second client

The page from a second client.

![Web page second client](10-web-page-second-client.png)

## Key Takeaways

- EIGRP needs a seed metric (`1000 100 255 1 1500`) when OSPF routes enter. Without it the routes are not advertised.
- OSPF needs the `subnets` keyword, or it takes only classful networks.
- ACL match counters are a quick way to prove which VLAN is really using NAT.

## Files

| File | Description |
|---|---|
| `OSPF-EIGRP-Redistribution-with-PAT-and-EtherChannel.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-boundary-router-route-table.png` to `10-web-page-second-client.png` | Verification screenshots |

*Lab completed on 14 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
