# Multi-Area OSPFv2 Enterprise Network with RIP Integration

<img src="OSPF Assignment.png"
     alt="Multi-Area OSPFv2 Enterprise Network with RIP Topology"
     width="100%"/>

## 1. Project Overview

This project is a comprehensive enterprise network lab designed to explore and implement advanced routing concepts using Cisco IOS routers in a simulated environment.

The network combines a multi-area OSPFv2 architecture with RIP v2 external routing domains, route redistribution, route summarization, special OSPF area types, virtual links, authentication, NAT, and default-route propagation.

The project was designed to provide hands-on experience with OSPF behavior, routing database structure, inter-area routing, external route handling, and network optimization.

The same topology was subsequently implemented using IPv6 with **OSPFv3 and RIPng**.

---

## 2. Network Topology

The network consists of multiple OSPF areas connected through Area 0, alongside two external RIP v2 routing domains.

### Routing Domains

- **OSPFv2 Autonomous System:** Main enterprise routing domain.
- **Upper RIP v2 Domain:** Connected to OSPF through R1.
- **Lower RIP v2 Domain:** Connected to OSPF through R8.
- **ISP Network:** External connectivity connected to R1.

### OSPF Areas

| Area | Routers | Area Type | Purpose |
|---|---|---|---|
| Area 0 | R1, R2, R3, R7 | Normal Area / Backbone | Core routing and backbone connectivity |
| Area 20 | R2, R4 | Normal Area | Inter-area connectivity and virtual-link transit |
| Area 30 | R3, R5 | Totally Stub Area | Reduced external and inter-area routing information |
| Area 40 | R7, R8 | NSSA | External route injection within an NSSA |
| Area 80 | R4, R10 | Normal Area | Additional OSPF routing domain |

---

## 3. Routing Implementation

### 3.1 OSPF Backbone – Area 0

OSPF was configured between R1, R2, R3, and R7 to establish the backbone area.

The backbone provides connectivity between the different OSPF areas and serves as the central routing domain.

The following concepts were implemented:

- OSPF neighbor establishment.
- Router ID configuration.
- Network advertisement.
- Inter-router connectivity.
- OSPF route exchange.
- Backbone connectivity between ABRs.

---

### 3.2 Area 20 – R2 and R4

OSPF was configured between R2 and R4 within Area 20.

This area also serves as the transit area for the virtual link connecting R2 and R4.

The implementation was used to study:

- Inter-area routing.
- Area Border Router behavior.
- Virtual-link requirements.
- OSPF backbone continuity.

---

### 3.3 Area 30 – Totally Stub Area

Area 30 was configured as a Totally Stub Area between R3 and R5.

This configuration reduces the routing information received by routers inside the area by restricting external and inter-area route advertisements while allowing a default route to provide connectivity outside the area.

This helped demonstrate:

- Stub-area behavior.
- Totally Stub Area characteristics.
- Reduced LSDB information.
- Default-route-based forwarding.
- The role of the ABR in controlling LSA propagation.

---

### 3.4 Area 40 – NSSA

Area 40 was configured as a Not-So-Stubby Area (NSSA) between R7 and R8.

The NSSA configuration allows external routes to be introduced into an area that restricts the normal propagation of Type 5 external LSAs.

This area was used to study:

- NSSA external route injection.
- Type 7 LSAs.
- Type 7-to-Type 5 LSA translation.
- NSSA ABR behavior.
- External route propagation across OSPF areas.

---

### 3.5 Area 80 – R4 and R10

OSPF was configured between R4 and R10 within Area 80.

This area provides an additional routing domain connected to the main OSPF network through R4.

Loopback interfaces were configured on R10 to simulate multiple networks and test OSPF advertisement and summarization.

---

## 4. OSPF Virtual Link

An OSPF virtual link was configured between R2 and R4 through Area 20.

The virtual link was implemented to establish logical connectivity to the OSPF backbone and demonstrate the role of a transit area in maintaining backbone connectivity.

This implementation helped explore:

- Virtual-link configuration requirements.
- Transit-area functionality.
- OSPF backbone connectivity.
- Router adjacency across a virtual link.
- The relationship between non-backbone areas and Area 0.

---

## 5. RIP v2 Integration

Two external RIP v2 routing domains were integrated into the OSPF network.

### 5.1 Upper RIP Domain – R1 and R6

RIPv2 was configured between R1 and R6.

R6 was configured with a default route pointing toward R1:

- Next-hop address: `192.168.1.1`

R1 acts as the redistribution point between RIP and OSPF.

RIP routes were redistributed into OSPF using:

```cisco
router ospf 1
 redistribute rip subnets
```

This allows RIP-learned networks to become available throughout the OSPF domain.

---

### 5.2 Lower RIP Domain – R8 and R9

RIPv2 was configured between R8 and R9.

R9 was configured with a default route pointing toward R8:

- Next-hop address: `60.0.0.1`

R8 acts as another redistribution point between RIP and OSPF.

RIP routes were redistributed into OSPF using:

```cisco
router ospf 1
 redistribute rip subnets
```

This implementation demonstrates how multiple external routing domains can be integrated into an OSPF enterprise network.

---

## 6. Default Route Propagation

### 6.1 Internet Default Route – R1

R1 was configured with a static default route pointing toward the ISP:

```cisco
ip route 0.0.0.0 0.0.0.0 50.0.0.2
```

The default route was advertised into OSPF using:

```cisco
router ospf 1
 default-information originate
```

This allows internal routers to learn a default route through OSPF.

Depending on the OSPF route classification, the route appears as an external route, commonly displayed as:

```text
O*E2
```

---

### 6.2 RIP Default Routes

Default routes were also configured in the external RIP domains to direct traffic toward the OSPF network.

- R6 → R1
- R9 → R8

This provides a default forwarding path from the external RIP domains toward the main enterprise network.

---

## 7. Route Redistribution

Route redistribution was implemented on two routers:

| Router | Source Protocol | Destination Protocol | Role |
|---|---|---|---|
| R1 | RIP v2 | OSPFv2 | Upper external routing integration |
| R8 | RIP v2 | OSPFv2 | Lower external routing integration |

The redistribution process allows routes learned through RIP to be advertised into the OSPF domain as external routes.

This was an important part of understanding:

- External route types.
- Redistribution between routing protocols.
- ASBR functionality.
- External route propagation.
- OSPF external metrics.

---

## 8. Route Summarization

Route summarization was implemented at both the OSPF area level and the external routing level.

### 8.1 Inter-Area Route Summarization

Area summarization was configured on the ABRs:

- R2
- R3
- R4
- R7

The purpose was to reduce the number of inter-area routes advertised into other areas and improve routing-table efficiency.

This demonstrates:

- ABR summarization.
- Inter-area route aggregation.
- Reduced routing-table size.
- Improved network scalability.

### 8.2 External Route Summarization

Autonomous System external route summarization was configured on:

- R1
- R8

These routers act as ASBRs for external routing information.

External route summarization helps aggregate redistributed routes before advertising them into the OSPF domain.

---

## 9. OSPF Loopback Advertisement

Loopback interfaces were configured on multiple routers to simulate different network prefixes.

The following command was applied to loopback interfaces:

```cisco
ip ospf network point-to-point
```

This changes the OSPF behavior of loopback advertisement, allowing the configured prefix to be advertised instead of the default host route behavior.

This was used to study:

- Loopback advertisement.
- OSPF network types.
- Prefix-length behavior.
- Route summarization using multiple loopback networks.

---

## 10. OSPF Authentication

OSPF authentication was configured on the Area 0 interfaces connecting R1, R2, R3, and R7.

Message Digest authentication was implemented to protect OSPF adjacency establishment and routing updates from unauthorized participation.

The implementation included:

- Authentication key configuration.
- Message Digest authentication.
- Interface-level authentication.
- Authentication consistency between neighboring routers.

Example configuration approach:

```cisco
interface FastEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 <KEY>
```

Authentication must be configured consistently on both sides of the OSPF adjacency.

---

## 11. NAT and Internet Connectivity

Network Address Translation was configured on R1 to provide external connectivity through the ISP.

An ACL was created to permit the internal networks that require NAT.

The networks included:

- `20.0.0.0`
- `30.0.0.0`
- `40.0.0.0`
- `60.0.0.0`
- `70.0.0.0`
- `80.0.0.0`

The wildcard mask used was:

```text
0.255.255.255
```

The NAT configuration allows the selected internal networks to use R1's external interface for connectivity toward the ISP.

The ISP loopback address used for connectivity testing was:

```text
90.1.1.1
```

The testing process included verifying internal reachability and connectivity toward the external ISP network.

---

## 12. OSPF Link-State Database (LSDB)

One of the main learning objectives of this project was understanding OSPF LSAs and how routing information is represented and propagated throughout the network.

The project provided practical exposure to the following LSA types:

| LSA Type | Name | Purpose |
|---|---|---|
| Type 1 | Router LSA | Describes router links within an area |
| Type 2 | Network LSA | Generated by the DR on multi-access networks |
| Type 3 | Summary LSA | Advertises inter-area networks |
| Type 4 | ASBR Summary LSA | Provides reachability information to an ASBR |
| Type 5 | External LSA | Advertises external routes into OSPF |
| Type 7 | NSSA External LSA | Advertises external routes within an NSSA |

Special attention was given to understanding the relationship between:

- Area types.
- LSA flooding scope.
- External route propagation.
- ABR behavior.
- ASBR functionality.
- Type 7-to-Type 5 translation.

---

## 13. Verification and Troubleshooting

The network was verified using Cisco IOS show and troubleshooting commands.

### OSPF Verification

```cisco
show ip ospf
show ip ospf neighbor
show ip ospf interface
show ip ospf database
show ip route ospf
show ip protocols
```

### Routing Table Verification

```cisco
show ip route
show ip route ospf
show ip route rip
show ip route 0.0.0.0
```

### RIP Verification

```cisco
show ip rip database
show ip protocols
```

### Summarization Verification

```cisco
show ip route
show ip ospf database summary
show ip ospf database external
```

### Authentication Verification

```cisco
show ip ospf interface
show ip ospf neighbor
```

### Connectivity Testing

```cisco
ping
traceroute
```

Connectivity was tested between internal networks, across OSPF areas, through redistributed RIP domains, and toward the ISP loopback.

---

## 14. Key Learning Outcomes

This project significantly improved my practical understanding of enterprise routing and OSPF architecture.

Key topics explored:

- Multi-Area OSPF design.
- Area 0 backbone architecture.
- ABR and ASBR roles.
- OSPF Virtual Links.
- Stub and Totally Stub Areas.
- NSSA configuration and behavior.
- LSA Types 1, 2, 3, 4, 5, and 7.
- RIP-to-OSPF redistribution.
- Default-route propagation.
- Inter-area summarization.
- External route summarization.
- Loopback advertisement behavior.
- OSPF Message Digest authentication.
- NAT and ACL configuration.
- Network troubleshooting and route verification.

---

## 15. IPv6 Implementation

The same project topology was also implemented using IPv6 routing protocols.

The IPv6 version included:

- OSPFv3 for multi-area routing.
- RIPng for external routing domains.
- IPv6 route redistribution.
- IPv6 route advertisement and verification.
- Practical comparison between IPv4 and IPv6 routing behavior.

This provided an opportunity to compare OSPFv2 with OSPFv3 and RIPv2 with RIPng while maintaining a similar network architecture.

---

## 16. Conclusion

This project was an important hands-on reference for studying OSPF in depth.

Instead of focusing only on basic configuration, it explored how OSPF behaves in a complex network containing multiple areas, different area types, external routing domains, summarization, redistribution, authentication, and default routing.

The project strengthened my routing and troubleshooting skills and provided a practical foundation for advanced enterprise networking and network automation.

**Technologies and Protocols:**

Cisco IOS | OSPFv2 | OSPFv3 | RIPv2 | RIPng | IPv4 | IPv6 | Route Redistribution | Route Summarization | NAT | ACL | OSPF Authentication | GNS3
