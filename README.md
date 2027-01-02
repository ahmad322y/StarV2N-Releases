<p align="center">
  <a href="https://github.com/ahmad322y/StarV2N-Releases/releases/latest">
    <img src="assets/logo-rounded.png" alt="StarV2N Logo" width="128" height="128" />
  </a>
</p>

# StarV2N — Next-Gen 6-Core Android VPN Client & DNS Changer

🇬🇧 **[English](README.md)** | 🇮🇷 **[فارسی](README_FA.md)** | 🇷🇺 **[Русский](README_RU.md)** | 🇨🇳 **[中文](README_ZH.md)**

[![Latest Release](https://img.shields.io/github/v/release/ahmad322y/StarV2N-Releases?style=flat-square&color=2563EB)](https://github.com/ahmad322y/StarV2N-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%208%2B-10B981?style=flat-square)](#download)
[![Cores](https://img.shields.io/badge/Engines-Xray%20%7C%20sing--box%20%7C%20Aether%20%7C%20MasterDnsVPN%20%7C%20DNSTT-06B6D4?style=flat-square)](#5-core-architecture)

**StarV2N** is a modern, fast, and resilient multi-core Android VPN client engineered for heavily restricted networks. It combines **five native tunneling cores** in a single lightweight app with a bilingual interface (English & Persian), customizable themes, pro-grade routing controls, and a dedicated **Free Hub** so users can connect even without a private subscription.

---

## 6-Core Architecture + Zero-Overhead DNS Changer

StarV2N automatically routes every profile to the optimal native core:

1. **Xray-core 26.x** — VLESS, REALITY, XHTTP / SplitHTTP, VMess, Trojan, Shadowsocks, TLS Fragment & Mux (TCP/XUDP/QUIC).
2. **sing-box 1.13+** — Hysteria2, Hysteria v1, TUIC, WireGuard, AnyTLS, SSH, SOCKS5, HTTP/HTTPS proxies & `allowInsecure` TLS fallback.
3. **Aether v2.5.0** (`@CluvexStudio`) — Userspace Rust WARP/MASQUE core (HTTP/3 & HTTP/2 + TLS Fragment, Gool, WARP-in-WARP, MiM & automatic clean endpoint discovery).
4. **MasterDnsVPN** (`@masterking32`) — Low-overhead ARQ DNS tunnel with multi-resolver load balancing and high packet-loss recovery.
5. **DNSTT** (`@anonvector`) — Noise + KCP + smux DNS tunnel over UDP, DoH, and DoT with uTLS fingerprinting.
6. **HTTP / SSL / SSH Payload Injector (`libinjector.so`)** — Native SSH + Custom HTTP Payload (`[crlf]`, `[split]`, `[delay_split]`), SSL/TLS SNI spoofing with ClientHello Fragmentation, and unlocked `.ehi` / `.hc` import.
7. **Zero-Overhead DNS Changer** — System-wide DNS tab (12+ presets + custom IPv4/IPv6 DNS + real UDP:53 ping test) with zero traffic routing overhead.

> **Full Enterprise VPN Protocols in `sing-box`:** Native non-root **OpenVPN (`.ovpn`)**, **WireGuard (`.conf`)**, **SSTP**, **IKEv2/IPsec**, **OpenConnect** (Cisco AnyConnect / GlobalProtect / Fortinet), and **ShadowTLS**.

---

## Key Features

- **Universal Subscription Engine:** Supports Base64 URIs, Plain URIs, Xray JSON arrays, Multi-server sing-box JSON profiles (auto-split & non-root sanitized), and Clash/Mihomo YAML.
- **Dedicated Free Hub (Separate Tab):**
  - 1-tap zero-config **Aether** tunnels (MASQUE Auto, HTTP/2 + Fragment, Gool, WireGuard Stealth, MiM).
  - Built-in **Cloudflare WARP WireGuard Generator** (RFC 7748 X25519 key generation + clean endpoint scanner).
  - Live open-source community feeds with protocol filters, batch ping testing, and 1-tap connect or save.
- **Visual Tunnel Builder:** Create `MasterDnsVPN`, `DNSTT` (UDP/DoH/DoT), and custom `Aether` profiles from a guided UI without writing URIs manually.
- **Pro Settings (v2rayNG & Happ Parity):**
  - Customizable **Mux** (TCP, XUDP, QUIC handling) and **TLS Fragment** (Length, Interval, Packets).
  - **Sniffing**, **routeOnly**, global **allowInsecure**, **Preferred IP Type (Auto / IPv4 / IPv6)**, **MTU**, and **Custom Routing Rules** (Direct / Proxy / Block).
  - **VPN** or **Proxy-Only** mode, **Allow LAN Sharing** (with live Wi-Fi/Hotspot IP & ports), custom/dynamic local port & optional proxy auth.
  - Per-subscription 1-RTT real-delay ping with live progress, collapsible subscription groups, 2-stage Smart Connect, Per-App Split Tunneling, Quick Settings Tile, and in-app updater.
- **Theme & Button Studio:** 6 full light/dark color themes + 4 animated Connect Button styles (`Neon Orb`, `Cyber Shield`, `Smart Capsule`, `Orbit Ring`) with live interactive preview.

---

## Download

Get the latest signed release APKs from the **[Releases Page](https://github.com/ahmad322y/StarV2N-Releases/releases/latest)**:

| APK File | Target Device |
|---|---|
| `StarV2N-vX.Y.Z-arm64-v8a.apk` | **Recommended** — Modern 64-bit Android devices |
| `StarV2N-vX.Y.Z-armeabi-v7a.apk` | Older 32-bit Android devices |
| `StarV2N-vX.Y.Z-universal.apk` | Universal build (all architectures) |

---

## Open-Source Credits & Acknowledgements

StarV2N stands on the shoulders of remarkable open-source privacy and anti-censorship projects. Huge thanks to their authors and maintainers:

| Project | Author / Org | Role in StarV2N |
|---|---|---|
| [Xray-core](https://github.com/XTLS/Xray-core) | @XTLS | VLESS, REALITY, XHTTP, VMess, Trojan, Shadowsocks, Fragment & Mux engine |
| [sing-box](https://github.com/SagerNet/sing-box) | @SagerNet | Hysteria2, Hysteria, TUIC, WireGuard, AnyTLS, SSH, SOCKS5 & HTTP engine |
| [Aether](https://github.com/CluvexStudio/Aether) | @CluvexStudio | Zero-config MASQUE (HTTP/3 & HTTP/2 + Fragment), Gool, WireGuard Stealth & MiM core |
| [PattNG](https://github.com/patterniha/PattNG) | @patterniha | Architectural inspiration for Android Aether & anti-censorship workflows |
| [MasterDnsVPN](https://github.com/masterking32/MasterDnsVPN) | @masterking32 | High-speed multi-resolver ARQ DNS tunneling core |
| [dnstt](https://github.com/anonvector/dnstt) / [SlipNet](https://github.com/anonvector/SlipNet) | @anonvector | Classic Noise + KCP + smux DNS tunneling (UDP, DoH & DoT with uTLS) |
| [tun2socks](https://github.com/xjasonlyu/tun2socks) | @xjasonlyu | High-throughput Android TUN-to-SOCKS5 packet forwarding engine |
| [V2ray-Config](https://github.com/barry-far/V2ray-Config) | @barry-far | Open-source community free server feeds in Free Hub |
| [Free-v2ray-Configs](https://github.com/0xRadikal/Free-v2ray-Configs) | @0xRadikal | Verified community free server feeds in Free Hub |
| [V2ray-Collector](https://github.com/MohammadBahemmat/V2ray-Collector) | @MohammadBahemmat | Pre-tested community free configs in Free Hub |
| [Freedom-V2Ray](https://github.com/MahanKenway/Freedom-V2Ray) | @MahanKenway | Auto-updated Iran-focused free configs in Free Hub |
| [v2ray-config](https://github.com/morpheusadam/v2ray-config) | @morpheusadam | Daily-measured free configs in Free Hub |
| [SolVPN](https://github.com/SoliSpirit/SolVPN) | @SoliSpirit | Multi-protocol community free configs in Free Hub |
| [circle-flags](https://github.com/HatScripts/circle-flags) | @HatScripts | Official circular SVG country flags across Home, Servers, Free Hub & Gaming DNS |
