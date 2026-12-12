# NOVA Enterprise Security Lab

A self-managed virtual enterprise-security lab for practicing network segmentation, identity services, endpoint telemetry, centralized logging, and security monitoring.

## Purpose
Simulate a small enterprise environment using VMware Workstation and security tooling. The project is for hands-on learning, repeatable experiments, troubleshooting, and portfolio evidence.

## Lab topology

| Component | Role | Address / network | Status |
|---|---|---|---|
| OPNsense | Routing and firewall segmentation | Gateways across `10.10.10.0/24`–`10.10.50.0/24` | Configured |
| NOVA-DC01 | Windows Server, AD and DNS | `10.10.30.10` | Configured |
| Windows client | Domain-joined endpoint | `10.10.20.10` | Configured |
| Ubuntu DMZ web server | Nginx web service | `10.10.40.10` | Configured |
| SEC-Elastic01 | Elasticsearch and Kibana | `10.10.50.20` | Installed; Kibana UI accessible |
| NOVA-Fleet01 | Dedicated Fleet Server host | `10.10.50.30` planned | VM setup in progress |

Networks:
- Management: `10.10.10.0/24`
- Internal: `10.10.20.0/24`
- Server / AD: `10.10.30.0/24`
- DMZ: `10.10.40.0/24`
- Security monitoring: `10.10.50.0/24`

The security network is VMware host-only VMnet4. Windows host adapter: `10.10.50.254`; OPNsense Security interface: `10.10.50.1`.

## Technology
VMware Workstation, OPNsense, Windows Server / Active Directory / DNS / Group Policy, Ubuntu Server, Nginx, Elasticsearch 9.5.7, Kibana 9.5.7, and planned Elastic Agent / Fleet deployment.

## Current limitations
The Fleet Server integration package and policy have been created in Kibana, but the Fleet Server host has not yet been deployed and endpoint agents have not been enrolled. Do not describe these planned capabilities as operational.

## Repository map
- `docs/architecture.md` — topology and component roles
- `docs/implementation-status.md` — verified progress
- `docs/security-and-safety.md` — lab boundaries and secret handling
- `docs/roadmap.md` — planned milestones
- `docs/evidence-log.md` — template for actual test evidence
- `docs/operations-runbook.md` — service and troubleshooting commands

## Safety
Use only systems and networks you own or are authorized to test. Never commit passwords, API keys, enrollment tokens, private keys, or Kibana encryption keys.
