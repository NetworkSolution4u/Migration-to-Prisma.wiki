**Current setup**
1. DC and DR in UK
2. Sites across the globe connected over MPLS to DCs in UK

**Challenges**
1. High latency for users in APAC when reaching workloads in UK DC.
2. Internet breakout in UK, so users don't get region specific content.
3. Cost of MPLS links are high
4. Longer lead time for new site addition

**Proposed Solution**

To address the limitations of the current MPLS-based hub-and-spoke architecture, proposal was to adopt Palo Alto Networks Prisma Access as cloud-delivered Secure Access Service Edge (SASE) platform.

The proposed architecture will provide secure, scalable, and resilient connectivity for datacentres, branch offices, and remote users through Prisma Access' globally distributed infrastructure.

**Datacentre Connectivity**

The Primary Datacentre (DC) and Disaster Recovery (DR) datacentre will be integrated with Prisma Access using Service Connections. This will enable secure connectivity between Prisma Access and internal applications hosted within the datacentres, allowing branch locations and remote users to access corporate resources through a consistent security framework.

**Branch Office Connectivity**

Global branch locations will be onboarded to Prisma Access using Remote Networks. Branch traffic will be securely routed to the nearest Prisma Access point of presence (PoP), where security policies will be enforced before traffic is forwarded to internal applications, SaaS services, or the Internet.

This approach removes the dependency on backhauling traffic through the UK datacentres and improves application performance for global users.

**Remote User Connectivity**

Remote and mobile users will connect to Prisma Access using the GlobalProtect (GP) client and Mobile User (MU) gateways. Users will automatically connect to the nearest Prisma Access gateway, ensuring secure, optimised access to corporate resources regardless of location.

All user traffic will be inspected and secured through a consistent set of security controls, providing the same level of protection whether users are working from the office, home, or while travelling.

**Key Benefits**
* Reduced reliance on costly MPLS circuits
* Improved performance through local ingress to Prisma Access
* Consistent security policy enforcement across all locations and users
* Secure access to datacentre-hosted and cloud-based applications
* Enhanced resilience through globally distributed Prisma Access infrastructure
* Simplified network architecture and operations
* Better user experience for branch and remote users worldwide
* Scalable platform capable of supporting future business growth and cloud adoption