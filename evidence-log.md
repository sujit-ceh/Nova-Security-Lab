# Evidence and Test Log

Record real results only. Do not mark a test as passed until its output or UI evidence has been reviewed.

## Entry template

### YYYY-MM-DD — Test name
- **Host:**
- **Purpose:**
- **Command / UI action:**
- **Expected result:**
- **Actual result:**
- **Status:** Not run / Passed / Failed / Inconclusive
- **Evidence:** Sanitized screenshot or output filename
- **Notes / remediation:**

## Existing milestones from the lab work

### December 2026 — Elasticsearch
- **Host:** `novaelastic01` (`10.10.50.20`)
- **Purpose:** Verify installation and service health.
- **Observed:** systemd status showed active; authenticated HTTPS API returned node/version information.
- **Version:** 9.5.7.
- **Status:** Passed at time of test.

### December 2026 — Kibana
- **Host:** `novaelastic01` (`10.10.50.20`)
- **Purpose:** Verify browser access from Windows host.
- **Observed:** Kibana welcome page displayed at `http://10.10.50.20:5601`.
- **Version:** 9.5.7.
- **Status:** Passed at time of test.

### December 2026 — Fleet integration policy
- **Integration:** `NOVA-Fleet-Server`, package version 1.6.1.
- **Policy:** `NOVA-Fleet-Server-Policy`.
- **Observed:** Policy created in Kibana.
- **Status:** Policy created; Fleet Server host deployment and agent enrollment pending.
