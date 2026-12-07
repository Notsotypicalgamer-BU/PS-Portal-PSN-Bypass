# PS Portal — Remote Play over WAN without Updates

**Author: Not So Typical Gamer**

## Overview

The Portal requires a PSN handshake once per session, then streams directly to the PS5's LAN IP. Away from home that IP is unreachable, so it hangs. Route the home subnet through a split WireGuard tunnel and block the update host via DNS. The PS5 and Portal then see each other as if on the same LAN, and the stream runs peer-to-peer — never through Sony's relay.

> The unfortunate part: the PS5 needs to be signed into PSN during **initial** Portal setup. If you already have the Portal paired, this works — the tunnel only needs to make the PS5's LAN IP reachable, and the Portal streams to it directly from its cached pairing.

## Requirements

- Travel router with a WireGuard client (OpenWrt / GL.iNet)
- Always-on home server (any Linux box)
- UDP port-forward on the home router
- Portal already paired with the PS5 (PSN sign-in + current firmware are only needed for the initial pairing, if not already done)

## Variables

| Var | Meaning | Example |
|---|---|---|
| `HOME_NET` | Home LAN subnet | `192.168.1.0/24` |
| `HOME_SERVER` | WireGuard server | `192.168.1.10` |
| `PS5` | Console | `192.168.1.20` |
| `PUBLIC_IP` | Home public IP or DDNS hostname | `203.0.113.5` |
| `TUNNEL_NET` | WireGuard subnet | `10.8.0.0/24` |
| `ROUTER_LAN_NET` | Travel-router LAN | `192.168.50.0/24` |
| `WG_PORT` | WireGuard port | `51820` |

## 1. Block updates

The Portal checks for updates only at `dwc.dl.playstation.net`. Block it in DNS.

```sh
# OpenWrt / dnsmasq
uci add_list dhcp.@dnsmasq[0].address='/dwc.dl.playstation.net/0.0.0.0'
uci add_list dhcp.@dnsmasq[0].address='/telemetry-web.api.playstation.com/0.0.0.0'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

Do not block `connectivitycheck.gstatic.com` / `www.google.com` (the Portal's online check), or `smetrics.aem.playstation.com` / `reporting.cdndex.io` (required for the handshake).

## 2. Server

```ini
[Interface]
PrivateKey = <server private>
Address = TUNNEL_NET.1/24
ListenPort = WG_PORT
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -s TUNNEL_NET -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -s TUNNEL_NET -j MASQUERADE

[Peer]
PublicKey = <client public>
AllowedIPs = TUNNEL_NET.2/32
```

```sh
wg-quick up wg0
```

Do not pin `-o <iface>` on the masquerade unless you are sure of the egress interface. Unraid egresses via `shim-br0`; pinning `br0` silently kills the tunnel.

## 3. Client (split tunnel)

```ini
[Interface]
PrivateKey = <client private>
Address = TUNNEL_NET.2/24

[Peer]
PublicKey = <server public>
Endpoint = PUBLIC_IP:WG_PORT
AllowedIPs = HOME_NET
PersistentKeepalive = 25
```

Split tunnel only: `AllowedIPs = HOME_NET`, never `0.0.0.0/0`. A full tunnel hijacks the router's default route and kills its internet.

If `wg-quick` is absent (GL.iNet), run manually:

```sh
#!/bin/sh
ip link del wg0 2>/dev/null
ip link add wg0 type wireguard
KEY=$(cat /etc/wireguard/client.key)
printf "[Interface]\nPrivateKey = %s\n\n[Peer]\nPublicKey = <server public>\nEndpoint = PUBLIC_IP:WG_PORT\nAllowedIPs = HOME_NET\nPersistentKeepalive = 25\n" "$KEY" > /etc/wireguard/wg0.conf
wg setconf wg0 /etc/wireguard/wg0.conf
ip addr add TUNNEL_NET.2/24 dev wg0 2>/dev/null
ip link set mtu 1420 up dev wg0
ip route add HOME_NET dev wg0 2>/dev/null
iptables -t nat -C POSTROUTING -s ROUTER_LAN_NET -o wg0 -j MASQUERADE 2>/dev/null || iptables -t nat -A POSTROUTING -s ROUTER_LAN_NET -o wg0 -j MASQUERADE
```

`mtu 1420` is correct for normal links. If it connects but video stalls or fails on large packets (hotel/cellular/PPPoE uplinks), drop to `mtu 1280`.

## 4. Firewall (OpenWrt only)

Add `wg0` to your **wan** zone as a `device`, not `network`. Confirm the zone index first:

```sh
uci show firewall | grep -E "zone.*\.name='wan'"
```

```sh
uci add_list firewall.@zone[N].device='wg0'   # N = your wan zone index
uci commit firewall
/etc/init.d/firewall reload
```

fw4 cannot resolve a hand-made interface via `network`; the forward silently never applies and every LAN→tunnel packet is rejected.

## 5. Port-forward

Forward UDP `WG_PORT` to `HOME_SERVER`.

## 6. Persistence

- Router: client script in `/etc/rc.local`, before `exit 0`.
- Server: `wg-quick up wg0` at boot (Unraid: `/boot/config/go`).
- Docker/Unraid: re-assert the masquerade/FORWARD rules on a cron (`*/15 * * * *`).

## Verify

```sh
wg show      # handshake = tunnel up
ping PS5     # reachable through the tunnel
```

Direct stream = conntrack shows `→ PS5:9296` (UDP video), not a Sony relay hop:

```sh
grep <portal-ip> /proc/net/nf_conntrack | grep 9296
```

## Notes

- **Dynamic IP:** if your home IP changes (common on residential ISP), use a DDNS hostname for `PUBLIC_IP` or the tunnel dies silently on every IP change.
- **Security:** the tunnel + port-forward exposes your home LAN to whoever holds the client key. Keep both private keys off anything shared.
- **Wi-Fi:** keep the Portal on 5 GHz and physically close to the travel router. Weak signal is the usual cause of lag — not the tunnel.
- The Portal hangs on its cached home IP away from home; the tunnel is what makes it reachable.
- Blocking updates is independent of the tunnel — keep both.

## Example deployment

> Just what this was tested on — none of it is required. Any equivalent hardware works.

- **Travel router:** GL.iNet Slate AX (GL-AXT1800), OpenWrt 23.05 / firmware 4.8.3, repeater mode.
- **Home server:** Unraid 7.2.4.
- **Console:** PS5 Pro (14.23, stock).
- **Home router:** ISP-provided gateway (port-forward via its app).

Values: `HOME_NET=192.168.1.0/24`, `HOME_SERVER=192.168.1.10`, `PS5=192.168.1.20`, `PUBLIC_IP=203.0.113.5`, `TUNNEL_NET=10.8.0.0/24`, `ROUTER_LAN_NET=192.168.50.0/24`, `WG_PORT=51820`.
