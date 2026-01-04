# Snort Setup Notes (Ubuntu-style)

## Install (example)
```bash
sudo apt update
sudo apt install snort -y
```

## Configure
- Set `HOME_NET` to your lab subnet in `/etc/snort/snort.conf`
- Ensure local rules are included:
  - `include $RULE_PATH/local.rules`

## Run Snort (example)
```bash
sudo snort -c /etc/snort/snort.conf -i eth0 -A fast -l /var/log/snort
```

## Validate alerts
Check:
- `/var/log/snort/alert_fast.txt`
- `/var/log/snort/alert`
