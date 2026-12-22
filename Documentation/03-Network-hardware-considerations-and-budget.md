# Network Equipment Selection & Cost Analysis

## 1. Equipment Budget Overview

This section outlines the equipment selection methodology and estimated costs associated with the proposed network infrastructure for Maury High School.

The network equipment was selected based on classroom connectivity requirements, switch port capacity, inter-floor communication, network segmentation, infrastructure scalability, and cost efficiency.

The proposed network architecture incorporates four 48-port managed access switches, one 24-port Layer 3 core switch, Cat6 Ethernet patch cables, and OM3 duplex multimode fiber-optic backbone connections.

The primary objective was to select networking equipment capable of supporting the school's current connectivity requirements while providing additional capacity for future expansion.

---

## 2. Managed Switch Selection and Capacity Planning

### 2.1 Classroom Connectivity Requirements

Each floor contains 20 classrooms requiring two Ethernet connections per classroom.

The minimum switch port requirement was calculated as follows:

**20 Classrooms × 2 Connections = 40 Ports**

The project requirements also specified an additional 10% port capacity to accommodate future expansion.

**40 Ports × 10% = 4 Additional Ports**

Therefore, each floor requires a minimum of **44 Ethernet ports** to satisfy classroom connectivity and expansion requirements.

### 2.2 Managed Switch Selection

A 48-port managed Ethernet switch was selected for each floor.

This configuration provides sufficient connectivity for the 40 classroom connections while exceeding the minimum expansion requirement.

| Capacity Requirement | Port Allocation |
|---|---:|
| Classroom Connections | 40 |
| Required Expansion Capacity (10%) | 4 |
| Minimum Required Ports | 44 |
| Selected Switch Capacity | 48 |
| Total Unallocated Ports | 8 |
| Available Expansion Capacity | 20% |

The selected switches provide eight additional ports beyond classroom connectivity requirements, representing 20% spare capacity relative to the 40 classroom connections.

This exceeds the project's minimum 10% expansion requirement.

The available capacity assumes that backbone uplinks use dedicated interfaces rather than consuming the 48 classroom-facing Ethernet ports.

### 2.3 Managed Switch Distribution

The proposed network incorporates four managed access switches distributed throughout the building.

- **Telecommunications Closet 1:** One 48-port managed switch.
- **Telecommunications Closet 2:** One 48-port managed switch.
- **Telecommunications Closet 3:** One 48-port managed switch.
- **Central Equipment Room:** One 48-port managed switch supporting basement classroom connectivity.

Although the central equipment room houses the core networking infrastructure, it also functions as the telecommunications distribution point for the basement.

Consequently, an additional managed switch was included to support basement classroom connections without relying exclusively on the core switch.

**Total Managed Access Switches: 4**

---

## 3. Core Switch Selection

### 3.1 Core Network Requirements

A 24-port Layer 3 core switch was selected to provide centralized connectivity between telecommunications closets, server infrastructure, and network security equipment.

The proposed core switch supports connections associated with:

- Three telecommunications closets.
- Five domain controllers.
- Five file servers.
- One network firewall.
- One basement managed access switch.

The core switch serves as the central distribution point for network traffic between floors and supporting infrastructure.

Assuming one interface per connected device or uplink, the proposed infrastructure requires approximately **15 core switch interfaces**.

This requirement is within the total port capacity of the selected 24-port core switch, subject to the availability of compatible fiber-optic and Ethernet interfaces.

### 3.2 Layer 3 Switching and VLAN Routing

A Layer 3 core switch was selected to support routing between logically separated network segments.

The proposed network design incorporates three primary VLAN categories:

- **Faculty VLAN:** Intended to support faculty network connectivity.
- **Student VLAN:** Intended to support student network connectivity.
- **Server VLAN:** Intended to separate centralized server infrastructure from classroom network segments.

The Layer 3 core switch provides the capability to perform inter-VLAN routing, allowing communication between VLANs when permitted by the network's routing and security configuration.

This design supports logical network segmentation while maintaining centralized connectivity between network resources.

---

## 4. Fiber-Optic Backbone Selection

### 4.1 Backbone Infrastructure Requirements

OM3 duplex multimode fiber-optic cabling was selected to establish backbone connections between the three telecommunications closets and the central equipment room.

The fiber backbone provides dedicated uplink connectivity between network distribution points and the core switching infrastructure.

### 4.2 Fiber Length and Cost Considerations

Because the telecommunications closets are located on different floors, the estimated distances to the central equipment room vary.

Rather than purchasing identical cable lengths for every connection, three different fiber-optic cable lengths were selected to accommodate the estimated installation distances.

This approach was intended to:

- Reduce unnecessary cable purchases.
- Minimize excess cable length.
- Support organized backbone connectivity.
- Improve overall equipment budget efficiency.

The proposed backbone incorporates three OM3 duplex multimode fiber connections, with individual cable lengths selected according to the estimated distance between each telecommunications closet and the equipment room.

---

## 5. Ethernet Patch Cable Requirements

### 5.1 Patch Cable Allocation

Cat6 Ethernet patch cables are required to establish physical connections between patch panels and managed access switches.

Additional patch cables are required to connect the domain controllers, file servers, and firewall to the core switching infrastructure.

The basement managed access switch also requires a connection to the core switch.

The estimated patch cable requirements are outlined below.

| Network Component | Required Patch Cables |
|---|---:|
| Classroom Patch Panel Connections | 160 |
| Domain Controllers | 5 |
| File Servers | 5 |
| Firewall | 1 |
| Basement Managed Switch Uplink | 1 |
| **Total Required Patch Cables** | **172** |

These calculations assume one Cat6 patch cable per classroom patch-panel connection, one copper connection per server and firewall, and one copper uplink between the basement managed switch and the core switch.

The three telecommunications closets utilize OM3 fiber-optic backbone connections and are therefore not included in the Cat6 patch cable allocation.

### 5.2 Patch Cable Procurement

Cat6 patch cables are sold in packages containing ten cables.

To accommodate the estimated 172 required connections, the project budget includes 18 packages.

**18 Packages × 10 Cables = 180 Patch Cables**

This provides eight additional patch cables beyond the estimated requirements.

**180 Purchased − 172 Required = 8 Spare Patch Cables**

The additional cables provide a small inventory reserve for replacements, maintenance, and minor connectivity changes.

**Total Patch Cable Cost:**

18 Packages × $21.98 = **$395.64**

---

## 6. Network Equipment Budget

The following table outlines the estimated equipment costs associated with the proposed network infrastructure.

| Equipment | Quantity | Unit Price | Total Cost |
|---|---:|---:|---:|
| 48-Port Managed Access Switch | 4 | $429.99 | $1,719.96 |
| 24-Port Layer 3 Core Switch | 1 | $319.00 | $319.00 |
| Cat6 Patch Cables (10-Pack) | 18 | $21.98 | $395.64 |
| OM3 Duplex Fiber Backbone - Telecom Closet 1 | 1 | $59.41 | $59.41 |
| OM3 Duplex Fiber Backbone - Telecom Closet 2 | 1 | $97.41 | $97.41 |
| OM3 Duplex Fiber Backbone - Telecom Closet 3 | 1 | $149.41 | $149.41 |
| **Total Network Equipment Cost** | | | **$2,740.83** |

**Estimated Network Equipment Budget: $2,740.83**

*Note: Costs exclude applicable taxes, shipping, installation labor, and additional equipment not included in this estimate.*

---

## 7. Equipment Selection Methodology

Several technical and financial considerations influenced the equipment selection process.

### 7.1 Port Capacity

Managed switches were selected based on classroom connectivity requirements and the project's minimum 10% expansion requirement.

The selected 48-port switches provide sufficient capacity for 40 classroom connections per floor while reserving additional ports for future expansion.

### 7.2 Network Architecture

A centralized Layer 3 core switch was selected to support connectivity between telecommunications closets, server infrastructure, and logically segmented networks.

This configuration provides a centralized location for inter-VLAN routing and network distribution.

### 7.3 Infrastructure Scalability

The proposed network design incorporates additional switch capacity to accommodate future connectivity requirements without immediately requiring additional access switches.

### 7.4 Backbone Connectivity

OM3 multimode fiber-optic cabling was selected to provide high-speed backbone connectivity between network distribution points.

Individual fiber cable lengths were selected based on estimated installation distances to reduce unnecessary material costs.

### 7.5 Cost Optimization

Equipment quantities were determined using classroom connectivity requirements, switch capacity calculations, estimated backbone distances, and anticipated infrastructure needs.

The revised patch cable allocation also includes a small reserve to accommodate replacements and minor future connectivity changes.

---

## 8. Network Equipment Budget Summary

The proposed network equipment budget totals **$2,740.83**, covering four managed access switches, one Layer 3 core switch, Cat6 Ethernet patch cables, and three OM3 duplex multimode fiber-optic backbone connections.

| Equipment Category | Estimated Cost |
|---|---:|
| Managed Access Switches | $1,719.96 |
| Layer 3 Core Switch | $319.00 |
| Cat6 Ethernet Patch Cables | $395.64 |
| OM3 Fiber-Optic Backbone Cables | $306.23 |
| **Total Network Equipment Cost** | **$2,740.83** |

**Total Estimated Network Equipment Budget: $2,740.83**

This estimate represents the cost of the selected network switching equipment, Ethernet patch cables, and fiber-optic backbone infrastructure.

The budget excludes firewall hardware, server equipment, fiber-optic transceivers, installation labor, taxes, shipping, and other supporting components.

These expenses will be addressed separately as part of the remaining infrastructure budget documentation.
