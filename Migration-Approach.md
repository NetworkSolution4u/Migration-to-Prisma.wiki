# Phase 1: Build and Validate the Prisma Foundation

## Deploy and configure:

* Prisma Access tenants
* Service Connections for Primary and DR datacentres
* Mobile User (MU) gateways
* Security policies
* Routing integration
* Monitoring and logging

During this phase, no production traffic is migrated.

### Outcome: Prisma Access is operational and ready to receive traffic without affecting users.

# Phase 2: Pilot Remote Users

Deploy GlobalProtect to a small group of IT and business pilot users.

## Validate:

* User authentication
* Application access
* Microsoft 365 performance
* Internet browsing
* VPN replacement functionality
* Security policy enforcement

### Outcome: User connectivity is proven in production with limited exposure.

# Phase 3: Migrate Remote Users in Waves

Gradually onboard remote users by region or business unit.

Example:

* IT Team
* UK Users
* Europe Users
* Americas Users
* APAC Users

This enables rapid rollback should issues arise while limiting the number of affected users.

### Outcome: Most users gain the benefits of Prisma Access without disrupting branch offices.

# Phase 4: Migrate Branch Sites Using Remote Networks

Select a small branch office as a pilot.

## Configure:

* Remote Network connections
* Local internet breakout
* Routing preferences
* Security policies

## Validate:

* Application connectivity
* Voice and video services
* Datacentre access
* SaaS application performance

Once validated, migrate additional branches in controlled waves.

## Recommended order:

* Small sites
* Medium sites
* Large and business-critical sites

### Outcome: Risk is reduced by proving the design on lower-impact sites before migrating major locations.

# Phase 5: Operate in Hybrid Mode

## During migration:

Some locations continue to use MPLS while others use Prisma Access.
This avoids a "big bang" cutover and provides straightforward rollback options.

### Outcome: Business operations continue uninterrupted while migration progresses.

# Phase 6: Optimise and Decommission MPLS

## Once all branches and users are migrated:

* Remove unnecessary MPLS circuits
* Optimise routing
* Enable additional Prisma Access capabilities
* Standardise security policies
* Update DR documentation

### Retain critical MPLS links for a short stabilisation period if required.