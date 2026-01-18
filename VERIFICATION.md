# Verification and Fixes (Simple)

Use this page when you want to confirm everything works or troubleshoot.

## Quick check

```bash
# Current forwarded port
ssh root@<gateway_ip> 'cat /tmp/protonvpn-port'

# Live service logs
ssh root@<gateway_ip> 'journalctl -u protonvpn-portforward.service -f'
```

If you see a port number and no errors in logs, the service is likely working.

## Check qBittorrent is connected

```bash
kubectl exec -n qbittorrent <pod-name> -- curl -s http://localhost:80/api/v2/transfer/info
```

Look for:

- "connection_status":"connected"
- "dht_nodes" greater than 0

## Check connections on the gateway

```bash
ssh root@<gateway_ip> 'conntrack -L | grep <port> | wc -l'
```

You should see a growing number of connections.

## Why `nc` to the public port can look broken

qBittorrent only answers BitTorrent handshakes. A normal TCP test like `nc` may hang even if the port is open. Use the qBittorrent API and connection counts instead.

## Common fixes

### Cannot reach 10.2.0.1

```bash
ssh root@<gateway_ip> 'wg show'
ssh root@<gateway_ip> 'ip route get 10.2.0.1'
```

You should see a route via `wgclt1`.

### qBittorrent API not responding

```bash
ssh root@<gateway_ip> 'curl -s http://<qbit_api_host>/api/v2/app/version'
```

If the API requires login, you must allow trusted local access or update the script to log in first.

### NAT-PMP test

```bash
ssh root@<gateway_ip> 'natpmpc -g 10.2.0.1 -a 1 0 tcp 60'
```

## Remove everything

```bash
ssh root@<gateway_ip> 'systemctl stop protonvpn-portforward.service'
ssh root@<gateway_ip> 'systemctl disable protonvpn-portforward.service'
ssh root@<gateway_ip> 'rm /etc/systemd/system/protonvpn-portforward.service'
ssh root@<gateway_ip> 'rm /root/unifi-portforward.sh'
ssh root@<gateway_ip> 'rm /tmp/protonvpn-port'
ssh root@<gateway_ip> 'rm /var/log/protonvpn-portforward.log'
ssh root@<gateway_ip> 'systemctl daemon-reload'
```
