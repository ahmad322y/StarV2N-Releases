<p align="center">
  <a href="https://github.com/ahmad322y/StarV2N-Releases/releases/latest">
    <img src="assets/logo-rounded.png" alt="StarV2N Logo" width="128" height="128" />
  </a>
</p>

# StarV2N — Шестиядерный Android VPN-клиент и DNS Changer нового поколения

🇬🇧 **[English](README.md)** | 🇮🇷 **[فارسی](README_FA.md)** | 🇷🇺 **[Русский](README_RU.md)** | 🇨🇳 **[中文](README_ZH.md)**

**StarV2N** — современный и быстрый Android VPN-клиент для обхода жёстких сетевых ограничений. Приложение объединяет **5 нативных ядер** в одном лёгком APK, поддерживает гибкую маршрутизацию, настраиваемые темы оформления и отдельный раздел **Free Hub** для бесплатного подключения без собственных конфигов.

---

## Шестиядерная архитектура + DNS Changer

1. **Xray-core 26.x** — VLESS, REALITY, XHTTP/SplitHTTP, VMess, Trojan, Shadowsocks, TLS Fragment и Mux (TCP/XUDP/QUIC).
2. **sing-box 1.13+** — Hysteria2, Hysteria v1, TUIC, WireGuard, AnyTLS, SSH, SOCKS5, HTTP/HTTPS и совместимость с `allowInsecure`.
3. **Aether v2.5.0** (`@CluvexStudio`) — Rust-ядро WARP/MASQUE (HTTP/3, HTTP/2 + TLS Fragment, Gool, MiM и автопоиск чистых шлюзов).
4. **MasterDnsVPN** (`@masterking32`) — скоростной DNS-туннель с ARQ и балансировкой по нескольким резолверам.
5. **DNSTT** (`@anonvector`) — DNS-туннель Noise + KCP + smux поверх UDP, DoH и DoT с uTLS.
6. **HTTP / SSL / SSH Payload Injector (`libinjector.so`)** — туннели SSH + HTTP Payload / SSL SNI + импорт открытых `.ehi`, `.ovpn` и `.conf`.
7. **DNS Changer** — мгновенная смена системного DNS без потери скорости + пинг UDP:53.

> **sing-box** включает нативную поддержку **OpenVPN (`.ovpn`)**, **SSTP**, **IKEv2/IPsec**, **OpenConnect** и **ShadowTLS** без root.

---

## Основные возможности

- **Универсальный парсер подписок:** Base64, URI, массивы Xray JSON, многосерверные профили sing-box и Clash/Mihomo YAML.
- **Раздел Free Hub:** бесплатные туннели **Aether** в одно касание, встроенный генератор **Cloudflare WARP (X25519)** со сканером IP и живые списки бесплатных серверов с GitHub.
- **Профессиональные настройки:** настраиваемые Mux и Fragment, Sniffing / `routeOnly`, режимы **VPN / Proxy-Only**, **раздача по LAN/Hotspot**, пользовательские правила маршрутизации, пинг для каждой подписки отдельно и Split Tunneling по приложениям.
- **Студия тем:** 6 цветовых тем (светлая/тёмная) и 4 анимированных стиля кнопки подключения.

---

## Скачать

Актуальные подписанные APK доступны на странице **[Releases](https://github.com/ahmad322y/StarV2N-Releases/releases/latest)** (`arm64-v8a` рекомендуется для современных устройств Android).

---

## Благодарности проектам с открытым исходным кодом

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
