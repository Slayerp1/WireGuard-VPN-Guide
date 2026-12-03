# WireGuard VPN Guide

A beginner-friendly guide to WireGuard: what it is, how it works, how to configure a self-hosted VPN, and the common mistakes around routing, DNS leaks and kill switches.

> All addresses in this guide are examples from documentation ranges (`203.0.113.0/24`, `198.51.100.0/24`) or generic private ranges. Replace them with your own.

---

## Table of Contents
1. [What is WireGuard](#what-is-wireguard)
2. [How it works](#how-it-works)
3. [Key concepts](#key-concepts)
4. [Server setup (Linux)](#server-setup-linux)
5. [Client setup](#client-setup)
6. [Full tunnel vs split tunnel](#full-tunnel-vs-split-tunnel)
7. [Kill switch behaviour](#kill-switch-behaviour)
8. [DNS leaks](#dns-leaks)
9. [Hardening the WireGuard port](#hardening-the-wireguard-port)
10. [Key rotation](#key-rotation)
11. [Troubleshooting](#troubleshooting)
12. [Security checklist](#security-checklist)

---

## What is WireGuard

WireGuard is a modern VPN protocol built into the Linux kernel (5.6+) and available on Windows, macOS, Android and iOS.

| Feature | WireGuard | OpenVPN / IPsec |
|---|---|---|
| Code size | ~4,000 lines | 100,000+ lines |
| Crypto | Fixed modern suite (Curve25519, ChaCha20-Poly1305, BLAKE2s) | Negotiated, many legacy options |
| Transport | UDP only | UDP or TCP |
| Handshake | 1 round trip | Several round trips |
| Stealth | Silent to unauthenticated packets | Usually responds |

Small code and no cipher negotiation mean a smaller attack surface and no downgrade attacks.

## How it works

- Every peer has a **key pair** (Curve25519). The public key is the peer's identity.
- Peers exchange public keys out of band (you paste them into config files).
- **Cryptokey routing**: each peer has a list of `AllowedIPs`.
  - *Outgoing*: a packet to an address in a peer's `AllowedIPs` is encrypted for that peer.
  - *Incoming*: a decrypted packet is only accepted if its source address is in that peer's `AllowedIPs`.
- A peer that does not have a valid key gets **no response at all**, so a port scan cannot tell WireGuard is there.

## Key concepts

| Term | Meaning |
|---|---|
| `PrivateKey` | Secret key of this machine. Never share it. |
| `PublicKey` | Identity of the other peer. |
| `PresharedKey` | Optional extra symmetric key (adds post-quantum resistance). |
| `Address` | The tunnel IP of this interface. |
| `AllowedIPs` | Routing table + access control for a peer. |
| `Endpoint` | Public `IP:port` of the other peer. |
| `PersistentKeepalive` | Sends a packet every N seconds to keep NAT mappings open (25 is common). |
| `ListenPort` | UDP port the server listens on (51820 by default). |

## Server setup (Linux)

```bash
sudo apt install wireguard
umask 077
wg genkey | tee server.key | wg pubkey > server.pub
```

`/etc/wireguard/wg0.conf`:

```ini
[Interface]
Address    = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <server-private-key>

[Peer]
# laptop
PublicKey  = <client-public-key>
AllowedIPs = 10.0.0.2/32
```

Enable forwarding and NAT so clients can reach the internet through the server:

```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-wg.conf
sudo sysctl --system
sudo iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE
sudo systemctl enable --now wg-quick@wg0
```

Open the port in the firewall (example with UFW):

```bash
sudo ufw allow 51820/udp
```

## Client setup

```ini
[Interface]
Address    = 10.0.0.2/32
PrivateKey = <client-private-key>
DNS        = 10.0.0.1

[Peer]
PublicKey           = <server-public-key>
Endpoint            = 203.0.113.10:51820
AllowedIPs          = 0.0.0.0/0, ::/0
PersistentKeepalive = 25
```

Check the tunnel:

```bash
sudo wg show          # look for "latest handshake"
curl https://icanhazip.com   # should show the server's public IP
```

## Full tunnel vs split tunnel

| Mode | `AllowedIPs` | Effect |
|---|---|---|
| Full tunnel | `0.0.0.0/0, ::/0` | All traffic goes through the VPN |
| Split (include) | `10.0.0.0/24` | Only the VPN subnet goes through the tunnel |
| Split (exclude) | Everything **except** some ranges | Most traffic in the tunnel, chosen services go direct |

WireGuard has no "exclude" option. To exclude a range you list the **complement**: every prefix of the internet except the one you want to skip. Tools such as WireGuard's own AllowedIPs calculator or a short Python script with the `ipaddress` module can compute it:

```python
import ipaddress
everything = ipaddress.ip_network("0.0.0.0/0")
skip = ipaddress.ip_network("198.51.100.0/24")
print(", ".join(str(n) for n in everything.address_exclude(skip)))
```

Typical reasons to exclude a range: latency-sensitive games, services that block VPN IPs, or the VPN server's own endpoint.

## Kill switch behaviour

A kill switch blocks all traffic that does not go through the tunnel, so nothing leaks if the tunnel drops.

- **WireGuard for Windows** enables its built-in kill switch automatically when `AllowedIPs` contains `0.0.0.0/0` or `::/0`. It blocks all non-tunnel traffic, **including** any ranges you tried to route directly.
- If you split-tunnel with a complement list instead of `/0`, the built-in kill switch is **off**. You then need your own firewall rules if you want leak protection.
- On Linux, `wg-quick` uses policy routing (`fwmark`) for full tunnels; a kill switch is usually added with nftables/iptables rules that drop traffic not leaving through `wg0`.

Decide which you value more: **no leaks** (kill switch, no internet if the VPN dies) or **availability** (fail-open to the normal connection).

## DNS leaks

A DNS leak happens when lookups bypass the tunnel and go to the ISP or router resolver.

Common causes:
- Windows "smart multi-homed name resolution" sends queries to **every** adapter's DNS server in parallel.
- Split tunnelling without a kill switch: the physical adapter still has the router as its DNS server.
- Browsers using their own DNS-over-HTTPS provider.

How to test:
- Online leak test sites (e.g. a DNS leak test page).
- Packet capture on the physical adapter: `pktmon` (Windows) or `tcpdump -i eth0 port 53` (Linux). You should see **no** port 53 traffic to the router.

Fixes:
- Set the DNS of **all** physical adapters to the VPN resolver while the tunnel is up.
- Disable smart multi-homed name resolution through Group Policy.
- Turn off the browser's own DoH if you want the VPN resolver to be used.

## Hardening the WireGuard port

- WireGuard carries **all** tunnel data on one UDP port. Never rate-limit that port as a whole, or you will throttle your own traffic.
- If you want flood protection, limit only **handshake initiation** packets (message type 1). Example with iptables `u32` + `hashlimit`:

```bash
iptables -A INPUT -p udp --dport 51820 \
  -m u32 --u32 "0>>22&0x3C@8=0x01000000" \
  -m hashlimit --hashlimit-above 5/sec --hashlimit-burst 10 \
  --hashlimit-mode srcip --hashlimit-name wginit -j DROP
```

- Some networks block uncommon UDP ports. Redirecting UDP 443 to the WireGuard port on the server gives a fallback that looks like QUIC traffic:

```bash
iptables -t nat -A PREROUTING -i eth0 -p udp --dport 443 -j REDIRECT --to-ports 51820
```

## Key rotation

Rotate keys periodically or when a device may be compromised:

1. Generate a new key pair on the client.
2. Add the new public key as a **new peer** on the server (new tunnel IP).
3. Switch the client to the new key and verify the handshake.
4. Remove the old peer from the server.

Doing it in this order means you never lose access during the change.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| No handshake | Wrong public key, port blocked, wrong endpoint |
| Handshake but no internet | IP forwarding off, missing NAT rule, firewall FORWARD chain |
| Websites hang, ping works | MTU too large; try `MTU = 1380` |
| DNS fails only | Resolver not listening on tunnel IP, firewall blocks port 53 on `wg0` |
| Works then drops after idle | Add `PersistentKeepalive = 25` behind NAT |

## Security checklist

- [ ] Private keys readable by root/SYSTEM only (`chmod 600`)
- [ ] One key pair per device, never reused
- [ ] Unused peers removed
- [ ] Firewall allows only the WireGuard UDP port
- [ ] DNS leak test passes
- [ ] Kill switch or fail-open decision made consciously
- [ ] Keys rotated on a schedule

---

## References
- https://www.wireguard.com/
- https://www.wireguard.com/papers/wireguard.pdf
- `man wg`, `man wg-quick`
