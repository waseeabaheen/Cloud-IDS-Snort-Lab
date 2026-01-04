# Traffic Tests (Lab)

> Run these only in a safe lab environment you control.

## 1) ICMP Ping
```bash
ping -c 3 <snort_sensor_ip>
```

## 2) Nmap SYN Scan
```bash
nmap -sS -p 1-1000 <snort_sensor_ip>
```

## 3) HTTP User-Agent test
```bash
curl -A "sqlmap" http://<snort_sensor_ip>/
```

## 4) DNS query burst (benign)
```bash
for i in {1..10}; do dig example.com @<dns_server_ip>; done
```
