# Install Guide (Easy Version)

Follow these steps in order. If you get stuck, check `VERIFICATION.md`.

## Step 1: Copy the files to your gateway

```bash
scp unifi-portforward.sh root@<gateway_ip>:/root/
scp protonvpn-portforward.service root@<gateway_ip>:/etc/systemd/system/
```

## Step 2: SSH into the gateway

```bash
ssh root@<gateway_ip>
```

## Step 3: Edit the script settings

Open `/root/unifi-portforward.sh` and update:

- `PROTON_GW` - ProtonVPN gateway IP (usually `10.2.0.1`).
- `QBIT_POD_IP` - qBittorrent pod VPN IP (example `192.168.1.10`).
- `QBIT_API` - qBittorrent Web API URL.
- `VPN_BRIDGE_INTERFACE` - interface that routes to your VPN pod network (example `brX`).

## Step 4: Make sure dependencies exist

You need these on the gateway:

- `natpmpc`
- `iptables`
- `curl`

If `natpmpc` is missing, install it using your gateway's package manager or bundle it manually.

## Step 5: Make the script executable

```bash
chmod +x /root/unifi-portforward.sh
```

## Step 6: Test it once

```bash
/root/unifi-portforward.sh
```

You should see log lines like:

```
YYYY-MM-DD HH:MM:SS - Starting NAT-PMP port forwarding loop...
YYYY-MM-DD HH:MM:SS - Got port 12345 from Proton VPN
YYYY-MM-DD HH:MM:SS - Updating qBittorrent at http://192.168.1.10:80 to use port 12345...
YYYY-MM-DD HH:MM:SS - Successfully updated qBittorrent to port 12345
```

Press Ctrl+C to stop the test.

## Step 7: Run it as a service

```bash
systemctl daemon-reload
systemctl enable protonvpn-portforward.service
systemctl start protonvpn-portforward.service
```

## Step 8: Check status

```bash
systemctl status protonvpn-portforward.service
journalctl -u protonvpn-portforward.service -f
```

## Step 9: Confirm the forwarded port

```bash
cat /tmp/protonvpn-port
```
