# Project Roadmap

## Phase 1 — Network and identity foundation
- [x] Create segmented VMware lab networks.
- [x] Deploy OPNsense.
- [x] Configure Active Directory and DNS.
- [x] Join a Windows client to `nova.local`.
- [x] Deploy Ubuntu DMZ web server.

## Phase 2 — Central logging platform
- [x] Install Elasticsearch 9.5.7.
- [x] Install Kibana 9.5.7.
- [x] Verify Kibana browser access.
- [x] Install Fleet Server integration assets and create a Fleet policy.

## Phase 3 — Fleet and endpoint telemetry
- [ ] Finish dedicated Ubuntu Fleet Server VM.
- [ ] Configure static IP `10.10.50.30`.
- [ ] Configure Fleet Server host URL and TLS trust.
- [ ] Install and enroll Fleet Server.
- [ ] Enroll Elastic Agent on NOVA-DC01.
- [ ] Enroll Elastic Agent on Windows client.
- [ ] Enroll Elastic Agent on Ubuntu DMZ server.
- [ ] Verify data arrival in Kibana Discover.

## Phase 4 — Detection and investigation
- [ ] Collect Windows Security events and selected PowerShell events.
- [ ] Collect Linux authentication and system logs.
- [ ] Create data views and baseline dashboards.
- [ ] Test failed logons, account changes, and suspicious process activity.
- [ ] Create and test detection rules and alerts.
- [ ] Document investigations and false-positive handling.

## Phase 5 — Portfolio evidence
- [ ] Capture sanitized architecture and configuration evidence.
- [ ] Write repeatable setup and recovery instructions.
- [ ] Document test cases, actual results, limitations, and lessons learned.
- [ ] Scan the repository for secrets before publishing.
