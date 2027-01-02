<p align="center">
  <a href="https://github.com/ahmad322y/StarV2N-Releases/releases/latest">
    <img src="assets/logo-rounded.png" alt="StarV2N Logo" width="128" height="128" />
  </a>
</p>

# StarV2N — 新一代六核 Android VPN 客户端与 DNS 切换器

🇬🇧 **[English](README.md)** | 🇮🇷 **[فارسی](README_FA.md)** | 🇷🇺 **[Русский](README_RU.md)** | 🇨🇳 **[中文](README_ZH.md)**

**StarV2N** 是一款面向高封锁网络环境打造的现代多核 Android VPN 客户端，在单个应用中原生集成 **5 大代理与抗封锁内核**，提供丰富的专业设置、主题与按钮样式定制，以及独立的 **Free Hub（免费节点中心）**，无需自有配置即可一键连网。

---

## 六核架构 + 零开销 DNS 切换器

1. **Xray-core 26.x** — 完整支持 VLESS、REALITY、XHTTP/SplitHTTP、VMess、Trojan、Shadowsocks、TLS Fragment 与 Mux（TCP/XUDP/QUIC）。
2. **sing-box 1.13+** — 支持 Hysteria2、Hysteria v1、TUIC、WireGuard、AnyTLS、SSH、SOCKS5、HTTP/HTTPS 代理及 `allowInsecure` 兼容。
3. **Aether v2.5.0**（`@CluvexStudio`）— 基于 Rust 的零配置 WARP/MASQUE 内核（HTTP/3 与 HTTP/2 + 分片、Gool、MiM 及自动优选节点扫描）。
4. **MasterDnsVPN**（`@masterking32`）— 低开销 ARQ 多解析器负载均衡 DNS 隧道内核。
5. **DNSTT**（`@anonvector`）— 基于 Noise + KCP + smux 的 UDP / DoH / DoT（uTLS）DNS 隧道。
6. **HTTP / SSL / SSH Payload Injector（`libinjector.so`）** — 支持自定义 HTTP Payload、SSL/TLS SNI 伪装分片及未加密 `.ehi` 导入。
7. **零开销 DNS Changer** — 独立 DNS 标签页，内置 12+ 节点与自定义 IPv4/IPv6 DNS 及真实 UDP:53 测速。

> **sing-box** 原生支持免 Root **OpenVPN（`.ovpn`）**、**WireGuard（`.conf`）**、**SSTP**、**IKEv2/IPsec**、**OpenConnect** 与 **ShadowTLS**。

---

## 核心特性

- **全能订阅引擎：** 支持 Base64、纯 URI、Xray JSON 数组、多节点 sing-box JSON（自动拆分并适配非 Root 环境）及 Clash/Mihomo YAML。
- **独立 Free Hub 免费专区：** 一键启动零配置 **Aether** 隧道、内置 **Cloudflare WARP（X25519）** 账号生成与优选 IP 扫描、以及实时社区开源节点测速与一键连接。
- **专业网络设置：** 可调 Mux 与 Fragment、Sniffing / `routeOnly`、**VPN / 仅代理（Proxy-Only）** 模式、**局域网共享（Allow LAN）**、自定义直连/代理/拦截规则、单订阅独立测速、分应用代理与内置自动更新。
- **主题与按钮工作室：** 6 套明暗双色主题 + 4 种动态连接按钮样式，支持实时交互预览。

---

## 下载安装

请前往 **[Releases 发布页](https://github.com/ahmad322y/StarV2N-Releases/releases/latest)** 下载最新签名 APK（现代 64 位手机推荐下载 `arm64-v8a` 版本）。

---

## 开源项目致谢

StarV2N 受益于以下优秀的开源项目与开发者社区：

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
