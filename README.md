# Simple ProtonVPN Port Forwarding for qBittorrent (Unifi Gateway)

This repo helps you keep qBittorrent reachable when it runs behind ProtonVPN. It runs a small script on your Unifi gateway to ask ProtonVPN for a forwarded port, then tells qBittorrent to use it.

If you can SSH to your gateway, you can set this up.

## What problem this solves

When qBittorrent sits behind a VPN, incoming connections usually fail because the VPN changes ports and blocks random traffic. ProtonVPN offers NAT-PMP port forwarding, but only from inside the VPN tunnel. Your Unifi gateway can reach the ProtonVPN tunnel and your qBittorrent pod, so it can bridge the two.

## What you get

- A script that requests a port every 45 seconds and keeps it alive.
- Automatic iptables rules to forward the port to your qBittorrent pod.
- Automatic updates to qBittorrent's listen port.
- Logs and a simple file that shows the current port.

## You will need

- SSH access to your Unifi gateway as `root`.
- A ProtonVPN server that supports port forwarding.
- `natpmpc`, `iptables`, and `curl` installed on the gateway.

## Files in this repo

- `unifi-portforward.sh` - The main script that does the port forwarding.
- `protonvpn-portforward.service` - A systemd service to run the script on boot.
- `INSTALL.md` - Step-by-step install guide.
- `VERIFICATION.md` - How to check if it works and fix issues.

## Quick start

```bash
# Copy files to your gateway
scp unifi-portforward.sh root@<gateway_ip>:/root/
scp protonvpn-portforward.service root@<gateway_ip>:/etc/systemd/system/

# SSH into the gateway
ssh root@<gateway_ip>

# Make script executable
chmod +x /root/unifi-portforward.sh

# Enable and start service
systemctl daemon-reload
systemctl enable protonvpn-portforward.service
systemctl start protonvpn-portforward.service

# Follow logs
journalctl -u protonvpn-portforward.service -f
```

## Configuration you must set

Edit `/root/unifi-portforward.sh` on the gateway and set these values:

- `PROTON_GW` - ProtonVPN gateway IP (default `10.2.0.1`).
- `QBIT_POD_IP` - qBittorrent pod VPN IP (example `192.168.90.10`).
- `QBIT_API` - qBittorrent Web API URL.
- `VPN_BRIDGE_INTERFACE` - interface that routes to your VPN pod network (example `br6`).

## Notes about qBittorrent login

The script calls the qBittorrent Web API. If your Web UI requires authentication, you must either:

- allow trusted local access from the gateway, or
- extend the script to log in before calling `setPreferences`.

## Simple diagram

```
Internet (ProtonVPN public IP:port)
    | NAT-PMP
Unifi Gateway (WireGuard, wgclt1)
    | DNAT + FORWARD to VPN bridge
qBittorrent pod (VPN network)
```
