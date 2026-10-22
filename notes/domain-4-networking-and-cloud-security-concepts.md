# Domain 4: Networking and Cloud Security Concepts (22%)

This domain covers how networks move data, how architecture limits an attacker's reach, and who secures what in the cloud. Questions stay at recognition depth: match a layer, port, model, or principle to a short definition or scenario.

## Understand network security

- **OSI model** (7 layers, conceptual). Used to describe where a problem or control sits. Real networks run TCP/IP.

| #   | OSI layer    | Job                                                   | Anchor examples                   |
| --- | ------------ | ----------------------------------------------------- | --------------------------------- |
| 7   | Application  | Network services for user apps                        | HTTP, DNS, SMTP                   |
| 6   | Presentation | Formatting, encryption, compression                   | TLS, character encoding           |
| 5   | Session      | Set up, manage, tear down sessions                    | Session establishment             |
| 4   | Transport    | End-to-end delivery                                   | TCP, UDP, port numbers            |
| 3   | Network      | Routing between networks using logical (IP) addresses | IP addresses, routers             |
| 2   | Data Link    | Frames on the local network                           | MAC addresses, switches, Ethernet |
| 1   | Physical     | Raw bits over a medium                                | Cables, radio, hubs               |

- Mnemonic, bottom up: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way.
- **TCP/IP model** (4 layers, what networks implement):

| TCP/IP layer          | OSI equivalent |
| --------------------- | -------------- |
| Application           | 7, 6, 5        |
| Transport             | 4              |
| Internet              | 3              |
| Network Access (Link) | 2, 1           |

- **TCP vs UDP:**
  - _TCP_: connection-oriented, three-way handshake, sequenced, retransmits lost segments. Web pages, file transfer.
  - _UDP_: connectionless, no delivery guarantee, low overhead. DNS lookups, streaming, voice.
  - "Reliable" → TCP. "Fast, tolerates loss" → UDP.
- **IPv4 vs IPv6:**
  - IPv4: 32-bit, dotted decimal (192.168.1.10), roughly 4.3 billion addresses, effectively exhausted.
  - IPv6: 128-bit, hexadecimal groups separated by colons (2001:db8::1). It exists **because IPv4 ran out**.
  - NAT lets many private internal hosts share one public IPv4 address. It extends IPv4; it does not replace it.
- **Well-known ports** (0-1023) to recognize on sight:

| Port | Protocol | Use                    | Note                             |
| ---- | -------- | ---------------------- | -------------------------------- |
| 21   | FTP      | File transfer          | Cleartext credentials            |
| 22   | SSH      | Encrypted remote admin | Secure replacement for Telnet    |
| 23   | Telnet   | Remote admin           | Everything in cleartext          |
| 25   | SMTP     | Server-to-server email | Secure variants exist            |
| 53   | DNS      | Name resolution        | Mostly UDP, frequent target      |
| 80   | HTTP     | Web                    | Unencrypted                      |
| 443  | HTTPS    | Web over TLS           | Secure replacement for HTTP      |
| 3389 | RDP      | Remote desktop         | Heavily attacked, limit exposure |

- Secure/insecure pairs: **23 → 22** and **80 → 443**.
- **Firewalls** filter on source/destination address, port, and protocol. Best practice is **default deny**, then allow only what the business needs.
  - _Stateless_ (packet filter): judges each packet alone, with no memory of connections.
  - _Stateful_: keeps a connection table, lets matching replies back in, drops unsolicited inbound traffic. The modern norm.
  - _Next-generation / application-aware_: identifies the real application, even one hiding on port 443.
- **VPN**: an encrypted tunnel over an untrusted network. Main service is **confidentiality** in transit; it can also authenticate endpoints and protect integrity. Building blocks: IPsec, TLS.
  - _Remote access_: one user's device runs a client and joins the corporate network.
  - _Site-to-site_: a permanent tunnel between two gateways links whole networks. Users run no client.
  - A VPN does not clean up an infected device, and it stops protecting data at the tunnel's end.
- **Wi-Fi**: WEP is broken, never use it. WPA2 (AES-based) is the long-time baseline. WPA3 is current and resists offline password guessing better. An open network has no encryption; that is where a VPN helps.
  - Hygiene: change the default admin password, strong passphrase, separate guest network.
- **Bluetooth**: discoverable mode and weak pairing codes are the risks. _Bluejacking_ = unsolicited messages; _bluesnarfing_ = data theft. Turn it off when idle, disable discoverability, refuse unexpected pairing, update firmware.
- **Embedded, ICS, and IoT**:
  - _Embedded system_: a computer inside a device with one job (infusion pump, smart TV, car).
  - _ICS_: embedded systems that run physical processes (power, water, manufacturing). SCADA supervises them.
  - _IoT_: everyday connected objects (cameras, thermostats, locks, printers).
  - Shared weaknesses: rare or no patches, long service lives, weak default credentials, open services nobody needs, too little power for endpoint agents. ICS adds safety and availability limits: you often cannot reboot it to patch.
  - Control of choice: **isolate them on their own segment**, change defaults, disable unused services, update firmware where possible.
- **Cues:**
  - "Routing" / "IP address" → Layer 3. "Frames" / "MAC" → Layer 2.
  - "Encrypted command-line admin" → SSH, 22. "Encrypted browsing" → HTTPS, 443.
  - "Tracks connection state" → stateful firewall.
  - "Employee on coffee-shop Wi-Fi" → VPN, confidentiality.
  - "Device can't be patched, has default password" → IoT/ICS, segmentation.

📖 Full lesson: [Network Security Basics: OSI Model, TCP/IP, Firewalls, and VPNs](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/network-security-osi-tcpip-firewalls-vpn/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Understand network security architecture

- **Flat network**: every device can reach every other device. One foothold (for example, a phished laptop) opens the whole network.
- **Lateral movement**: an attacker spreading from the first compromised host to others. Limiting it is the main goal of network architecture.
- **Segmentation**: split the network into zones and force traffic between them through a control point, where it can be denied and logged. It does not stop the first compromise; it shrinks the **blast radius**.
- **Firewall zones:**

| Zone      | Trust | Contents                           | Policy                                                  |
| --------- | ----- | ---------------------------------- | ------------------------------------------------------- |
| Untrusted | None  | The internet                       | Reaches published DMZ services only                     |
| DMZ       | Low   | Public web, mail, external DNS     | Accepts internet inbound, tightly limited toward inside |
| Trusted   | High  | Users, internal servers, databases | No unsolicited inbound from internet or DMZ             |

- **DMZ** logic: a compromised web server leaves the attacker in the buffer zone, still blocked from internal systems.
- **VLAN**: logical Layer 2 segmentation on a managed switch. Each VLAN is its own broadcast domain, so one switch acts like several networks. Traffic between VLANs goes through a router or firewall.
  - Trap: a VLAN organizes traffic; it only secures traffic if the inter-VLAN point enforces rules. Switch misconfiguration can leak traffic.
- **Micro-segmentation**: per-workload policy (each server, VM, or app), usually enforced in software (host firewalls, virtualization or cloud platform). Stops lateral movement **inside** a segment, for example web server → database directly.
- Ladder, coarse to fine: **zones → VLANs → micro-segmentation**.
- **Defense in Depth**: stack independent controls so one failure does not expose the asset. Mix administrative (policy, training), physical, and technical (firewall, segmentation, endpoint protection, access control, encryption) layers, because unlike controls fail for unlike reasons.
- **Castle-and-moat (perimeter) model**: hard outer wall, trusted interior. Its flaw is **implicit trust based on network location**. It broke because:
  - Cloud and remote work dissolved the perimeter.
  - Insiders and stolen credentials are already inside.
  - A trusted interior makes lateral movement easy.
- **Zero Trust**: core principle **never trust, always verify**. No trust from network location, including the VPN or the data center.
  - _Verify explicitly_: every request is authenticated and authorized using identity, device health, and other signals. MFA is central.
  - _Least privilege_: only the specific resource the request needs.
  - _Assume breach_: design as if the attacker is already inside, and monitor continuously.
  - _Micro-segmentation_: provides the many small enforcement points.
  - It is an architecture, not a product. It still grants access, per request and verified.

|              | Perimeter                   | Zero Trust                  |
| ------------ | --------------------------- | --------------------------- |
| Trust source | Location (inside = trusted) | Nothing implicit            |
| When checked | Once, at the edge or login  | Every request, continuously |
| Access scope | Broad internal access       | Least privilege             |
| Interior     | Assumed safe                | Assume breach               |
| Enforcement  | Perimeter firewall          | Many small boundaries       |

- Zero Trust keeps firewalls, zones, and DMZs; it removes the trust assumption behind them. It fits with Defense in Depth.
- **Cues:**
  - "Host a public-facing server" / "between the internet and the internal network" → DMZ.
  - "Lateral movement", "blast radius" → segmentation.
  - "Per workload" → micro-segmentation. "Logical Layer 2 separation" → VLAN.
  - "No single point of failure", "layered" → Defense in Depth.
  - "Assume breach", "no implicit trust" → Zero Trust.
- **Trap:** distractors such as "trust but verify" or "trust internal users" are not Zero Trust. Any option granting access because a request comes from inside is the perimeter mistake.

📖 Full lesson: [Network Security Architecture: Zero Trust, Defense in Depth, Segmentation](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/network-security-architecture-zero-trust-defense-in-depth/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

## Understand cloud security

- **Five essential characteristics (NIST)**. A service needs all five to count as cloud:

| Characteristic         | Meaning                                                             | Trigger phrase         |
| ---------------------- | ------------------------------------------------------------------- | ---------------------- |
| On-demand self-service | Provision it yourself via portal/API, no human                      | "No human interaction" |
| Broad network access   | Usable over ordinary networks from common clients (laptops, phones) | "Any device, anywhere" |
| Resource pooling       | Many tenants share the provider's hardware                          | "Shared among tenants" |
| Rapid elasticity       | Capacity grows and shrinks quickly, sometimes automatically         | "Scales with demand"   |
| Measured service       | Usage metered and billed                                            | "Pay per use"          |

- Resource pooling is why tenant isolation matters so much.
- **Service models:**

| Model | Provider runs                        | Customer runs                      | Example                        |
| ----- | ------------------------------------ | ---------------------------------- | ------------------------------ |
| IaaS  | Facilities, hardware, virtualization | OS, middleware, apps, data, access | Virtual machines, storage      |
| PaaS  | Everything through OS and runtime    | Apps, data, access                 | Managed database, app platform |
| SaaS  | The whole stack, including the app   | Data, users, settings              | Web email, CRM                 |

- **Deployment models**, identified by who shares it:
  - _Public_: the general public, pooled and logically isolated. Cheapest, most scalable.
  - _Private_: one organization, on premises or hosted. More control, higher cost, less elastic.
  - _Hybrid_: two or more distinct clouds bound together (usually private + public). "Burst to public at peak" → hybrid.
  - _Community_: a defined group with shared requirements (for example, agencies under the same regulation), costs and governance shared.
- **Shared responsibility model:**
  - Provider = security **OF** the cloud: facilities, physical access, power, hardware, host network, virtualization and tenant isolation.
  - Customer = security **IN** the cloud: data and its classification and encryption, identities and permissions, access policies, service configuration.
  - The provider supplies the controls. Turning them on correctly is the customer's job.

| Layer                                       | IaaS     | PaaS     | SaaS     |
| ------------------------------------------- | -------- | -------- | -------- |
| Facilities, hardware                        | Provider | Provider | Provider |
| Virtualization                              | Provider | Provider | Provider |
| OS and patching                             | Customer | Provider | Provider |
| Runtime, middleware                         | Customer | Provider | Provider |
| Application                                 | Customer | Customer | Provider |
| Your data, identities, access, and settings | Customer | Customer | Customer |

- Customer share is largest in IaaS, smallest in SaaS. **Data and identities are always the customer's**, SaaS included (accounts, MFA, permissions, sharing settings).
- Contracts and SLAs can assign operational tasks, but legal accountability for personal data never leaves the organization that gathered it. Anything the SLA does not promise defaults to the customer.
- **Scenarios:**
  - Bucket set to public read, data leaks → customer misconfiguration. Fixes: restrictive defaults, config review, least privilege, encrypt before upload.
  - Provider's data center breached or tenant isolation broken → provider.
  - "Who patches the VM's OS in IaaS?" → customer. "Who patches the platform in PaaS?" → provider.
- **Trap:** any option claiming that migrating hands data accountability to the provider is always wrong.

📖 Full lesson: [Cloud Security: Shared Responsibility, IaaS vs PaaS vs SaaS, Deployment Models](https://www.savemycert.com/revision/isc2-certified-in-cybersecurity/cloud-security-shared-responsibility-service-models/?utm_source=github&utm_medium=readme&utm_campaign=isc2-cc-study-guide)

[← Back to the study guide](../README.md)
