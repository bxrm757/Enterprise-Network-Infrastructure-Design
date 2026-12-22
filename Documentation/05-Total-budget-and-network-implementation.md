# Total Budget & Network Implementation

## 1. Project Budget Overview

This section consolidates the estimated infrastructure costs associated with the proposed wired network design for Maury High School.

The project encompasses three above-ground floors and one basement level, supporting a total of 80 classrooms through structured Cat6 cabling, managed network switches, OM3 fiber-optic backbone connections, and centralized networking infrastructure.

The proposed network incorporates a Layer 3 core switch, managed access switches, server connectivity, and a Fortinet firewall to support network segmentation and controlled access between student, faculty, and server networks.

The final budget combines the previously documented wired network materials, network equipment, and firewall hardware costs.

---

## 2. Consolidated Network Infrastructure Budget

The following table provides a consolidated breakdown of the estimated network infrastructure expenses.

| Infrastructure Category | Estimated Cost |
|---|---:|
| Wired Network Infrastructure | $2,359.70 |
| Network Equipment | $2,740.83 |
| Firewall Hardware | $2,944.50 |
| **Total Estimated Infrastructure Cost** | **$8,045.03** |

**Total Estimated Project Budget: $8,045.03**

This estimate represents the combined costs of the specified network materials and equipment.

The budget excludes applicable taxes, shipping, installation labor, server hardware, fiber-optic transceivers, licensing, and other supporting infrastructure expenses not included in the original equipment estimates.

The total should therefore be considered a preliminary infrastructure materials and equipment estimate rather than a complete deployment cost.

---

## 3. Proposed Network Implementation

The network implementation plan outlines the proposed installation and integration of the infrastructure components across the four-story facility.

The design follows a centralized network architecture in which the equipment room houses the core switch, firewall, and server infrastructure.

Three telecommunications closets provide network distribution to the above-ground floors, while the equipment room also supports basement classroom connectivity.

### 3.1 Structured Cabling Installation

The proposed installation includes:

1. Installing Cat6 Ethernet cabling between classroom outlets and their respective telecommunications distribution points.
2. Terminating horizontal cabling using Cat6 keystone jacks and patch panels.
3. Installing dual-port wall plates in each classroom.
4. Connecting patch panel ports to managed access switches using Cat6 patch cables.
5. Organizing cabling to support maintenance, troubleshooting, and future infrastructure expansion.

Each classroom requires two Ethernet connections, resulting in 160 classroom connections throughout the building.

### 3.2 Network Switching Infrastructure

Four 48-port managed access switches provide connectivity across the building.

- One managed switch supports basement classrooms.
- Three managed switches support the above-ground floors.
- One centralized Layer 3 core switch interconnects the network infrastructure.

Each managed switch provides sufficient capacity for 40 classroom connections while allowing additional capacity for future expansion, subject to uplink interface requirements.

### 3.3 Fiber-Optic Backbone Connectivity

The proposed network utilizes OM3 duplex multimode fiber-optic cabling to establish backbone connections between the three telecommunications closets and the central equipment room.

Different fiber lengths were selected according to estimated distances between distribution points.

The basement managed switch connects directly to the core switch through a Cat6 Ethernet connection.

### 3.4 Firewall and Network Security

A Fortinet firewall is positioned between the ISP connection and the internal core switch.

The proposed logical network design incorporates three VLANs:

| VLAN | Network Segment | Subnet |
|---|---|---|
| VLAN 10 | Students | 192.168.10.0/24 |
| VLAN 20 | Faculty | 192.168.20.0/24 |
| VLAN 30 | Servers | 192.168.30.0/24 |

The Layer 3 core switch provides the proposed inter-VLAN routing functionality.

Access between network segments would be controlled through appropriately configured access control lists and security policies to support the principle of least privilege.

---

## 4. Floor-by-Floor Network Design

The following sections present the proposed network infrastructure for each floor of Maury High School.

Each floor-level diagram illustrates the placement of networking equipment, classroom connectivity, and supporting infrastructure.

### 4.1 Basement Floor

*A potentially unsafe link has been removed*

The basement contains the central equipment room, which serves as the primary network distribution point for the building.

The equipment room houses the Layer 3 core switch, firewall, server infrastructure, and a dedicated managed access switch supporting basement classroom connectivity.

The basement access switch provides network connections to 20 classrooms through structured Cat6 cabling.

### 4.2 First Floor

*A potentially unsafe link has been removed*

The first floor contains a telecommunications closet responsible for distributing network connectivity to 20 classrooms.

A 48-port managed switch provides classroom connectivity through Cat6 cabling and patch panels.

An OM3 duplex multimode fiber-optic backbone connects the telecommunications closet to the centralized core switch.

### 4.3 Second Floor

*A potentially unsafe link has been removed*

The second floor follows the same general network distribution architecture as the first floor.

A dedicated telecommunications closet contains managed switching equipment and structured cabling terminations.

The managed switch supports 40 classroom Ethernet connections and communicates with the core network through an OM3 fiber-optic backbone.

### 4.4 Third Floor

*A potentially unsafe link has been removed*

The third floor contains the final telecommunications closet within the proposed network infrastructure.

A 48-port managed switch provides wired connectivity to the floor's 20 classrooms.

The telecommunications closet connects to the central equipment room through an OM3 duplex multimode fiber-optic backbone.

This configuration maintains a consistent network distribution architecture across the three above-ground floors.

---

## 5. Network Validation and Testing Plan

Following installation, the proposed network would require validation to confirm connectivity, configuration accuracy, and infrastructure performance.

Recommended testing procedures include:

- **Cable Testing:** Verify Cat6 cable continuity, termination quality, and compliance with applicable cabling requirements.
- **Fiber Connectivity:** Verify fiber-optic backbone connections and compatible transceiver operation.
- **Switch Connectivity:** Confirm communication between managed access switches and the core switch.
- **VLAN Configuration:** Verify that classroom devices are assigned to their intended VLANs.
- **Inter-VLAN Routing:** Test authorized communication between network segments.
- **Access Control:** Confirm that unauthorized traffic between VLANs is appropriately restricted.
- **Firewall Connectivity:** Verify internet connectivity and the intended perimeter security policies.
- **Server Connectivity:** Confirm that authorized devices can access required authentication and file services.

These procedures represent proposed implementation and validation activities rather than completed deployment tests.

---

## 6. Project Summary

The Maury High School network infrastructure project demonstrates the planning and design considerations involved in developing a scalable wired network for a multi-story educational facility.

The proposed architecture supports 80 classrooms across four floors, providing 160 classroom Ethernet connections through managed switching infrastructure and structured Cat6 cabling.

OM3 duplex multimode fiber-optic backbone connections provide inter-floor connectivity, while a centralized Layer 3 core switch supports network distribution and inter-VLAN routing.

The proposed firewall and VLAN segmentation model introduce security considerations intended to support controlled access between student, faculty, and server networks.

The consolidated infrastructure materials and equipment estimate totals **$8,045.03**, excluding installation labor, taxes, shipping, and additional components not included in the original budget.

Overall, the project demonstrates practical knowledge of network architecture, structured cabling, switching infrastructure, IP addressing, network segmentation, equipment selection, capacity planning, and technical cost analysis.

**Project Status:** Proposed network infrastructure design and implementation plan. Physical deployment and production validation were not performed.
