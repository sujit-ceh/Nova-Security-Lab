# Implementation Status

Last updated: 2026-12-12. Update only after checking the actual system.

## Implemented / verified
- VMware lab networks for Management, Internal, Server, DMZ, and Security zones.
- OPNsense deployed with lab interfaces.
- Active Directory domain `nova.local` configured on NOVA-DC01 (`10.10.30.10`).
- Windows client joined to the domain (`10.10.20.10`).
- Ubuntu DMZ web server configured with Nginx (`10.10.40.10`).
- Elasticsearch 9.5.7 installed on `novaelastic01` (`10.10.50.20`).
- Elasticsearch service and authenticated HTTPS API were verified.
- Kibana 9.5.7 installed and accessible from the Windows host.
- Kibana `server.host` configured as `0.0.0.0`.
- Kibana encryption keys generated and stored in the Kibana keystore.
- Fleet Server integration assets installed in Kibana.
- Fleet integration policy `NOVA-Fleet-Server-Policy` created.

## In progress / not yet verified
- Dedicated Ubuntu VM `NOVA-Fleet01` (`10.10.50.30`) setup.
- Fleet Server host deployment and enrollment.
- Elastic Agent enrollment on NOVA-DC01, Windows client, and Ubuntu DMZ host.
- Verification that endpoint data arrives in Elasticsearch.
- Kibana data views, dashboards, detection rules, and alert tests.

## Important distinction
Creating Fleet Server integration assets and a policy in Kibana does not install Fleet Server on a host. Host deployment and agent enrollment are separate steps.

## Evidence to record for each completed item
Date/time, host/IP, command or UI action, expected result, actual result, evidence filename, and any remediation.
