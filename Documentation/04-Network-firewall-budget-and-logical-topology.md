# Network Firewall Budget & Logical Topology

## 1. Firewall Budget Overview

This section outlines the firewall selection methodology, estimated equipment cost, and proposed logical network topology for Maury High School.

The network security architecture was designed to support approximately 200–300 users while providing controlled connectivity between student, faculty, and server networks.

A Fortinet firewall was selected as the proposed perimeter security device to protect the internal network from unauthorized external access and provide a centralized point for managing traffic entering and leaving the school's network.

The design also incorporates VLAN segmentation and Layer 3 switching to logically separate different categories of network traffic.

The primary objectives of the proposed security architecture include:

- Establishing a network security boundary between the internal network and the internet.
- Separating student, faculty, and server network traffic.
- Supporting controlled communication between VLANs.
- Applying the principle of least privilege to network access.
- Providing centralized routing and security policy enforcement.
- Supporting the school's anticipated network capacity.

---

## 2. Firewall Selection and Capacity Planning

### 2.1 Firewall Selection

A Fortinet firewall was selected based on the project's anticipated network requirements and the estimated number of users requiring connectivity.

The proposed firewall was evaluated against a target environment of approximately 200–300 users, including students, faculty, and other authorized personnel.

The firewall is positioned between the internet service provider (ISP) connection and the internal core switch.

This placement establishes a centralized security boundary for traffic entering and leaving the school's internal network.

### 2.2 Firewall Responsibilities

The proposed firewall is intended to support the following security functions:

- **Perimeter Security:** Inspect and control traffic between the internal network and external networks.
- **Access Control:** Apply firewall policies that permit or deny network traffic according to defined security requirements.
- **Traffic Inspection:** Evaluate network traffic against configured security rules and supported inspection capabilities.
- **Network Protection:** Reduce exposure to unauthorized connections and potentially malicious external traffic.
- **Security Policy Enforcement:** Support centralized management of permitted network communications.

The availability and performance of these capabilities depend on the selected Fortinet model, configuration, and applicable licensing.

---

## 3. Logical Network Topology

### 3.1 Network Architecture Overview

The proposed logical topology illustrates how the firewall, Layer 3 core switch, managed access switches, and server infrastructure are interconnected.

The network utilizes a centralized architecture in which the core switch provides connectivity between the school's network distribution points.

The proposed connectivity includes:

1. A 2 Gbps fiber internet connection provided by T-Mobile.
2. A Fortinet firewall positioned at the network perimeter.
3. A centralized Layer 3 core switch.
4. Four managed access switches distributed across the building.
5. Three OM3 multimode fiber-optic backbone connections.
6. Centralized domain controller and file server infrastructure.
7. Separate VLANs for student, faculty, and server traffic.

The central equipment room houses the core switch, firewall, and supporting server infrastructure while also providing managed switching for basement classroom connectivity.

### 3.2 Internet and Firewall Connectivity

The proposed internet connection provides up to 2 Gbps of bandwidth through the selected ISP service.

The firewall connects to the ISP-facing network and establishes the security boundary between external connectivity and the school's internal network.

A Cat6 Ethernet patch cable connects the firewall's internal interface to the core switch.

This configuration allows internet-bound traffic to pass through the firewall before reaching external networks.

The final implementation would require verification that the firewall's interfaces and security inspection throughput can support the selected internet connection.

### 3.3 Core and Access Switch Connectivity

The Layer 3 core switch provides centralized connectivity between the school's managed access switches and server infrastructure.

The proposed connections include:

- **Basement:** Managed access switch connected to the core switch through Cat6 Ethernet.
- **Telecommunications Closet 1:** Managed access switch connected through an OM3 fiber-optic backbone.
- **Telecommunications Closet 2:** Managed access switch connected through an OM3 fiber-optic backbone.
- **Telecommunications Closet 3:** Managed access switch connected through an OM3 fiber-optic backbone.
- **Server Infrastructure:** Domain controllers and file servers connected to the centralized network.

This architecture supports centralized network distribution while allowing classroom devices to connect through their respective floor-level access switches.

---

## 4. VLAN Segmentation and IP Addressing

### 4.1 VLAN Design

The proposed network incorporates three VLANs to logically separate student, faculty, and server traffic.

VLAN segmentation allows devices to be organized into separate broadcast domains, reducing unnecessary Layer 2 communication between different network groups.

The proposed VLAN configuration is outlined below.

| VLAN ID | Network Segment | Subnet | Purpose |
|---|---|---|---|
| VLAN 10 | Students | 192.168.10.0/24 | Student network connectivity |
| VLAN 20 | Faculty | 192.168.20.0/24 | Faculty network connectivity |
| VLAN 30 | Servers | 192.168.30.0/24 | Centralized server infrastructure |

Each VLAN uses a /24 subnet mask, providing 254 usable IPv4 host addresses within its respective subnet.

The proposed addressing scheme separates network resources by their intended function while supporting centralized routing through the Layer 3 core switch.

### 4.2 Student Network: VLAN 10

**Network Address:** 192.168.10.0/24

VLAN 10 is designated for student network connectivity.

The purpose of this VLAN is to separate student devices from faculty systems and centralized server infrastructure.

Under the proposed security model, student devices should not receive unrestricted access to faculty or server networks.

Communication with other network segments would require explicitly permitted routing and security policies.

### 4.3 Faculty Network: VLAN 20

**Network Address:** 192.168.20.0/24

VLAN 20 is designated for faculty network connectivity.

Separating faculty devices from student devices allows the school to establish different access requirements for authorized personnel.

Faculty systems may require access to resources such as centralized authentication services, shared files, and administrative applications.

Access to these resources should be restricted according to operational requirements and the principle of least privilege.

### 4.4 Server Network: VLAN 30

**Network Address:** 192.168.30.0/24

VLAN 30 is designated for centralized server infrastructure.

The proposed server environment includes:

- Five domain controllers.
- Five file servers.

Separating these systems into a dedicated VLAN provides a logical boundary between centralized infrastructure and classroom devices.

Communication with the server VLAN should be limited to authorized services and devices.

For example, student and faculty devices may require access to specific authentication services without requiring unrestricted access to the entire server network.

---

## 5. Inter-VLAN Routing and Security Policies

### 5.1 Layer 3 Routing

The proposed network utilizes a Layer 3 core switch to support communication between VLANs.

Because each VLAN operates within a separate IP subnet, communication between these network segments requires Layer 3 routing.

The core switch can provide this functionality through configured VLAN interfaces and appropriate routing settings.

However, enabling inter-VLAN routing does not automatically establish secure access restrictions.

Additional security policies are necessary to control which devices and services can communicate between network segments.

### 5.2 Principle of Least Privilege

The proposed security architecture follows the principle of least privilege, meaning network access should be limited to the resources necessary for authorized operations.

Examples of intended access restrictions include:

- **Student-to-Faculty Traffic:** Restrict direct access unless specifically authorized.
- **Student-to-Server Traffic:** Permit only required services, such as approved authentication or educational resources.
- **Faculty-to-Server Traffic:** Allow access to authorized services and shared resources.
- **Server-to-Server Traffic:** Permit communication necessary for server administration and service functionality.
- **Internet-Bound Traffic:** Route external traffic through the perimeter firewall for applicable security inspection and policy enforcement.

These restrictions represent proposed security requirements.

Actual enforcement would require appropriate access control lists, firewall policies, routing configurations, or a combination of these controls.

### 5.3 Firewall and Inter-VLAN Traffic Considerations

In the proposed topology, the Layer 3 core switch provides inter-VLAN routing while the firewall operates at the network perimeter.

This distinction is important because traffic routed directly between VLANs by the core switch may not traverse the perimeter firewall.

Therefore, inter-VLAN access restrictions would need to be enforced through appropriate Layer 3 switch access control lists or an alternative design that routes selected internal traffic through the firewall.

The final security configuration should ensure that network segmentation policies are enforced at the appropriate points within the infrastructure.

---

## 6. Network Firewall Budget

The following table outlines the estimated firewall hardware cost for the proposed network security infrastructure.

| Equipment | Quantity | Unit Price | Total Cost |
|---|---:|---:|---:|
| Fortinet Firewall | 1 | $2,944.50 | $2,944.50 |
| **Total Firewall Equipment Cost** | | | **$2,944.50** |

**Total Estimated Firewall Budget: $2,944.50**

This estimate represents the hardware cost of the selected firewall.

The budget does not include additional licensing, security subscriptions, support agreements, installation labor, taxes, shipping, or other associated expenses unless already included in the quoted purchase price.

The exact Fortinet model and licensing requirements should be verified before final procurement.

---

## 7. Firewall Selection Methodology

Several considerations influenced the selection of the proposed firewall.

### 7.1 Network Capacity

The firewall was selected with the intention of supporting approximately 200–300 users across the school's network environment.

The final hardware selection should be validated against expected concurrent connections, network traffic volume, and enabled security services.

### 7.2 Perimeter Security

The firewall was positioned between the ISP connection and the internal core switch to establish a centralized security boundary for external network traffic.

### 7.3 Network Segmentation

VLANs were incorporated to logically separate student, faculty, and server networks.

This design supports the development of access control policies appropriate to each network segment.

### 7.4 Access Control

The proposed security model emphasizes least-privilege access between network segments.

Traffic restrictions would be enforced through appropriately configured routing policies, access control lists, and firewall rules.

### 7.5 Cost Considerations

The firewall was included as a dedicated network security investment within the proposed infrastructure budget.

Its estimated hardware cost of $2,944.50 will remain separate from other network infrastructure expenses until the final project budget is completed.

---

## 8. Firewall Budget and Logical Topology Summary

The proposed firewall and logical network architecture were designed to support centralized connectivity, network segmentation, and controlled access to school resources.

The Fortinet firewall establishes the proposed perimeter security boundary, while the Layer 3 core switch supports routing between the student, faculty, and server VLANs.

The network incorporates three primary VLANs:

- **VLAN 10:** Students — 192.168.10.0/24
- **VLAN 20:** Faculty — 192.168.20.0/24
- **VLAN 30:** Servers — 192.168.30.0/24

The proposed segmentation model supports the principle of least privilege by allowing access restrictions to be defined between network groups.

The **estimated firewall hardware budget is $2,944.50**, excluding additional licensing, installation, and other applicable expenses.

This section demonstrates the application of network security architecture, VLAN segmentation, IP addressing, Layer 3 routing, firewall placement, and security equipment budgeting.
