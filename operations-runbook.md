# Operations Runbook

## Connect to Elastic VM
From Windows PowerShell:

```powershell
ssh novaadmin@10.10.50.20
```

## Elasticsearch
```bash
sudo systemctl status elasticsearch --no-pager
sudo systemctl start elasticsearch
sudo systemctl restart elasticsearch
```

## Kibana
```bash
sudo systemctl status kibana --no-pager
sudo systemctl start kibana
sudo systemctl restart kibana
```

## Logs
```bash
sudo journalctl -u elasticsearch -n 60 --no-pager
sudo journalctl -u kibana -n 60 --no-pager
```

## URLs
- Kibana: `http://10.10.50.20:5601`
- Elasticsearch API: `https://10.10.50.20:9200`

Use credentials locally. Never paste passwords, enrollment tokens, API keys, or encryption keys into chat, screenshots, Git commits, or issue trackers.

## Troubleshooting sequence
1. Capture exact error and timestamp.
2. Check service status.
3. Check relevant logs.
4. Verify DNS, routing, firewall policy, and TLS trust.
5. Change one setting at a time.
6. Re-test and document the result.
