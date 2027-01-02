<p align="center">
  <a href="https://github.com/ahmad322y/StarV2N-Releases/releases/latest">
    <img src="assets/logo-rounded.png" alt="StarV2N Logo" width="128" height="128" />
  </a>
</p>

# StarV2N — کلاینت اندروید ۶هسته‌ای VPN و تغییر DNS و پیشرفته VPN

🇬🇧 **[English](README.md)** | 🇮🇷 **[فارسی](README_FA.md)** | 🇷🇺 **[Русский](README_RU.md)** | 🇨🇳 **[中文](README_ZH.md)**

**StarV2N** یک کلاینت اندروید مدرن، سریع و پایدار برای عبور از شدیدترین محدودیت‌های شبکه است که **۵ هسته بومی قدرتمند** را در یک برنامه سبک با رابط کاربری فارسی و انگلیسی، استودیوی تم و دکمه اتصال، تنظیمات حرفه‌ای و **بخش جداگانه سرورهای رایگان (Free Hub)** ترکیب می‌کند.

---

## معماری ۶هسته‌ای (6-Core Engine) + تغییر DNS

StarV2N هر پروتکل را به‌طور هوشمند روی بهترین هسته بومی اجرا می‌کند:

1. **Xray-core 26.x** — پشتیبانی کامل از VLESS، REALITY، XHTTP/SplitHTTP، VMess، Trojan، Shadowsocks، TLS Fragment و Mux (TCP/XUDP/QUIC).
2. **sing-box 1.13+** — پشتیبانی از Hysteria2، Hysteria v1، TUIC، WireGuard، AnyTLS، SSH، SOCKS5، پروکسی HTTP/HTTPS و اجرای ایمن کانفیگ‌های `allowInsecure`.
3. **Aether v2.5.0** (`@CluvexStudio`) — هسته Rust برای اتصال بدون نیاز به کانفیگ روی WARP/MASQUE (HTTP/3 و HTTP/2 با Fragment، Gool، WireGuard Stealth، MiM و اسکنر خودکار Endpoint سالم).
4. **MasterDnsVPN** (`@masterking32`) — تونل DNS پرسرعت با پروتکل ARQ کم‌سربار و لودبالانسینگ هوشمند روی چند Resolver.
5. **DNSTT** (`@anonvector`) — تونل DNS کلاسیک با رمزنگاری Noise + KCP + smux روی UDP، DoH و DoT همراه با uTLS.
6. **HTTP / SSL / SSH Payload Injector (`libinjector.so`)** — پشتیبانی بومی از SSH + HTTP Payload (`[crlf]`, `[split]`, `[delay_split]`)، تغییر SNI با Fragment و ایمپورت فایل‌های `.ehi` باز.
7. **بخش اختصاصی DNS Changer** — تغییر فوری DNS کل گوشی با سربار صفر (شکن، الکترو، رادار گیم، ۴۰۳، کلودفلر، ادگارد + DNS دلخواه و تست پینگ واقعی UDP پورت ۵۳).

> **پروتکل‌های سازمانی کامل در `sing-box`:** پشتیبانی بومی بدون روت از **OpenVPN (`.ovpn`)**، **WireGuard (`.conf`)**، **SSTP**، **IKEv2/IPsec**، **OpenConnect** و **ShadowTLS**.

---

## امکانات کلیدی

- **موتور اشتراک همه‌کاره:** پشتیبانی کامل از Base64، لینک ساده، آرایه Xray JSON، فایل چندسروری sing-box (تفکیک خودکار سرورها بدون نیاز به Root) و Clash/Mihomo YAML.
- **تب جداگانه سرورهای رایگان (Free Hub):**
  - اتصال ۱لمسی رایگان با **Aether** بدون نیاز به داشتن هیچ اشتراک یا کانفیگی.
  - **تولیدکننده رایگان Cloudflare WARP** (تولید کلید X25519 استاندارد + اسکنر IP تمیز).
  - دریافت زنده، فیلتر پروتکل، تست پینگ دسته‌جمعی و اتصال مستقیم از مخازن باز گیت‌هاب.
- **سازنده گرافیکی تونل DNS و Aether:** ساخت پروفایل‌های `MasterDnsVPN`، `DNSTT` و `Aether` با فرم ساده داخل برنامه.
- **تنظیمات حرفه‌ای:** Mux و Fragment قابل ویرایش، Sniffing و routeOnly، حالت **VPN یا Proxy-Only**، **اشتراک روی LAN/هات‌اسپات**، قوانین مسیریابی سفارشی (مستقیم/پروکسی/مسدود)، پینگ جداگانه هر اشتراک، فیلترشکن انتخابی برنامه‌ها، تایل کنترل سنتر و آپدیتر داخلی.
- **استودیوی تم و دکمه اتصال:** ۶ تم رنگی روشن و تیره + ۴ استایل انیمیشن‌دار برای دکمه اتصال (`گوی نئونی`، `سپر امنیتی`، `کلید کپسولی` و `حلقه راداری`) با پیش‌نمایش زنده.

---

## دانلود نسخه رسمی

آخرین فایل‌های APK امضاشده را از **[صفحه انتشارها (Releases)](https://github.com/ahmad322y/StarV2N-Releases/releases/latest)** دریافت کنید:

- **`arm64-v8a`** (پیشنهادی برای گوشی‌های اندروید جدید)
- **`armeabi-v7a`** (برای گوشی‌های قدیمی‌تر ۳۲ بیتی)
- **`universal`** (نسخه جامع برای همه دستگاه‌ها)

---

## قدردانی از پروژه‌های منبع‌باز (Credits)

ساخت StarV2N با تکیه بر پروژه‌های ارزشمند منبع‌باز زیر ممکن شده است؛ با سپاس از تمام توسعه‌دهندگان این پروژه‌ها:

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
