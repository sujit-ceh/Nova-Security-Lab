# NOVA Enterprise Security Lab — Architecture

## Objective
Model a segmented enterprise network and progressively centralize security telemetry for investigation and dashboards.

## Logical topology

```text
Windows host (Kibana browser / SSH)
             |
     VMware host-only VMnet4
             |
   Security network 10.10.50.0/24
       |                 |
 OPNsense .1        SEC-Elastic01 .20
                    Elasticsearch /
                    Kibana
                         |
               Planned NOVA-Fleet01 .30

OPNsense routes and filters:
Management 10.10.10.0/24
Internal   10.10.20.0/24
Servers    10.10.30.0/24
DMZ        10.10.40.0/24
Security   10.10.50.0/24
```

## Hosts

| Host | Address | Role |
|---|---|---|
| OPNsense | `10.10.10.1`, `.20.1`, `.30.1`, `.40.1`, `.50.1` on respective interfaces | Inter-zone routing and firewall |
| NOVA-DC01 | `10.10.30.10` | Active Directory, DNS, Group Policy |
| Windows client | `10.10.20.10` | Domain-joined endpoint |
| nova-dmz-web | `10.10.40.10` | Ubuntu / Nginx DMZ server |
| novaelastic01 | `10.10.50.20` | Elasticsearch and Kibana |
| nova-fleet01 | `10.10.50.30` planned | Fleet Server |

## Intended telemetry flow
1. Install Elastic Agent on approved lab endpoints.
2. Enroll agents with Fleet Server.
3. Fleet Server communicates with Elasticsearch and Kibana.
4. Endpoint integrations collect selected Windows or Linux events.
5. Investigate events in Kibana Discover and dashboards.

This is the target design, not a claim that the full flow is already operational. Fleet Server and endpoint enrollment remain pending.

## Access assumptions
Use OPNsense rules to permit only necessary source, destination, and port combinations. Do not use broad any-to-any rules. Do not expose management services to the public internet.
