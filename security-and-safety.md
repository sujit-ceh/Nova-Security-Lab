# Security, Privacy, and Lab Safety

## Authorized scope
This is a self-contained learning lab made from virtual machines controlled by the project owner. Testing is limited to these lab assets and networks. Do not scan, exploit, capture, or modify systems outside this authorized environment.

## Network isolation
- Keep lab networks isolated from production and third-party networks.
- Use OPNsense rules to control inter-zone access.
- Expose management interfaces only to trusted lab management systems.
- Do not port-forward Elasticsearch, Kibana, SSH, or Fleet services to the public internet.

## Secrets policy
Never commit or upload passwords, reset-password output, Elasticsearch enrollment tokens, Kibana encryption keys, API keys, service-account tokens, SSH private keys, TLS private keys, browser cookies, or session tokens. Store secrets locally in the relevant application keystore or an appropriate secret manager.

## Data handling
Use synthetic accounts and test events wherever possible. Do not import real employee, customer, or personal data. Sanitize logs and screenshots before sharing.

## Change control
Record the current state before changes. Make one change at a time, test both allowed and denied behavior, record the result, and document rollback steps.
