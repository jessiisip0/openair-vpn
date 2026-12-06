<div align="center">
  
  <!-- Beautiful HTML Banner -->
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:56ccf2,100:2f80ed&height=200&section=header&text=OpenAir%20VPN&fontSize=70&fontColor=ffffff&fontAlignY=40&desc=Free%20as%20air.%20Open%20as%20sky.&descAlignY=60&descSize=22&animation=fadeIn" width="100%" />

  <br/>

  <!-- Badges -->
  <p>
    <img src="https://img.shields.io/badge/price-100%25%20FREE-brightgreen?style=for-the-badge&logo=opensourceinitiative" alt="price" />
    <img src="https://img.shields.io/badge/version-1.0.0-blueviolet?style=for-the-badge&logo=github" alt="version" />
    <img src="https://img.shields.io/badge/status-active-success?style=for-the-badge&logo=statuspage" alt="status" />
    <img src="https://img.shields.io/badge/no%20ads-no%20logs-no%20limits-critical?style=for-the-badge&logo=shield" alt="no ads" />
    <img src="https://img.shields.io/badge/license-MIT-yellow?style=for-the-badge&logo=opensourceinitiative" alt="license" />
  </p>

  <h3>🌤️ OpenAir VPN — free as air, open as sky.</h3>

  <p><i>«Internet freedom shouldn't cost a thing.»</i></p>

  <p>
    <a href="#-quick-start">Quick Start</a> •
    <a href="#-why-free">Why Free</a> •
    <a href="#-features">Features</a> •
    <a href="#-configurations">Configurations</a> •
    <a href="#-faq">FAQ</a>
  </p>
</div>

---

## 📖 About the Project

**OpenAir VPN** is built on a simple conviction: access to the open internet is a basic need, not a luxury product. So everything here is free — every server, every protocol, every feature. No subscription, no ads, no premium tier, no hidden caps.

> 🌤️ **Our promise:** free as air. Open as sky. No strings attached.

The repository bundles ready-to-use configurations for **VLESS + Reality, Trojan, WireGuard, and Shadowsocks**, along with simple setup guides and scripts that keep your subscriptions fresh automatically.

---

## 🆓 Why Free?

Most "free" VPNs are free in name only — they monetize your data, throttle your speed, or lock the good servers behind a paywall. OpenAir takes a different path:

| Typical "free" VPN | OpenAir VPN |
|---|---|
| ❌ Ads & trackers | ✅ No ads, no tracking |
| ❌ Data or speed caps | ✅ No caps |
| ❌ Premium-only servers | ✅ Every server is free |
| ❌ Email / account required | ✅ No registration |
| ❌ Trial that expires | ✅ Free forever |

The project is sustained by community contributions and voluntary donations — never by selling your traffic.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🆓 **100% free** | Every feature, server, and protocol — no paywall |
| 🚀 **Fast nodes** | Optimized servers with low ping |
| 🔒 **Modern encryption** | VLESS + XTLS Reality, Trojan, WireGuard, Shadowsocks |
| 🧩 **Cross-platform** | Windows, macOS, Linux, Android, iOS |
| 🔄 **Auto-update** | One-command subscription refresh |
| 🕵️ **No logs** | Zero traffic logging, zero registration |
| 🧠 **Beginner-friendly** | Step-by-step guides for every OS |

---

## ⚡ Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/username/openair-vpn.git
cd openair-vpn
2. Pick your client
Platform	Recommended client	Link
🪟 Windows	v2rayN / NekoRay	Download
🍎 macOS	V2Box / FoXray	Download
🐧 Linux	NekoBox / v2rayA	Download
🤖 Android	v2rayNG / NekoBox	Download
📱 iOS	Streisand / FoXray	Download
3. Import your subscription
Copy a link from subscriptions.md and paste it into your client:

text
vless://...#OpenAir-Node-01
4. Connect and breathe freely 🌐
⚠️ Important: configurations are provided "as is" for personal and educational use. Comply with the laws of your country.

📂 Repository Structure
text
openair-vpn/
├── configs/             # Ready-made configs by protocol
│   ├── vless/
│   ├── trojan/
│   ├── shadowsocks/
│   └── wireguard/
├── scripts/             # Subscription auto-update scripts
├── docs/                # Detailed guides
├── subscriptions.md     # Current subscription links
└── README.md
🛠 Configurations
<details> <summary><b>VLESS + XTLS Reality</b> — recommended</summary>
Protocol: VLESS

Transport: tcp + XTLS Reality

Port: 443

Obfuscation: TLS 1.3

Ping: ~30–60 ms (Europe)

</details><details> <summary><b>Trojan</b> — compatibility and reliability</summary>
Protocol: Trojan

Transport: grpc

Port: 443

Obfuscation: HTTPS

</details><details> <summary><b>WireGuard</b> — maximum speed</summary>
Protocol: WireGuard

Port: 51820/UDP

Ideal for streaming and gaming

</details><details> <summary><b>Shadowsocks</b> — lightweight and simple</summary>
Protocol: Shadowsocks 2022

Cipher: chacha20-ietf-poly1305

Port: 8388

</details>
❓ FAQ
<details> <summary><b>Is it really free? Where's the catch?</b></summary>
There is no catch. No ads, no data selling, no premium tier. The project runs on community effort and voluntary donations.

</details><details> <summary><b>Will it stay free?</b></summary>
Yes. "Free as air" is the founding rule of this project — it's written into the license and the project charter.

</details><details> <summary><b>Do you keep logs?</b></summary>
No. We do not log traffic and do not require registration.

</details><details> <summary><b>Why is the connection sometimes slow?</b></summary>
Speed depends on server load and your ISP. Try another location from the subscription list.

</details><details> <summary><b>Can I use it on a router?</b></summary>
Yes, WireGuard and Shadowsocks configurations work on OpenWrt and Keenetic.

</details>
🤝 Support & Contributions
⭐ Star the repository — it's the best motivation!

🐛 Found a bug? Open an Issue.

💡 Got an idea? Create a Pull Request.

💬 Discussions — in the Discussions section.

⚖️ License
Distributed under the MIT license. See LICENSE for details.

<div align="center"> <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2f80ed,100:56ccf2&height=120&section=footer" width="100%" />
<sub>Made with ❤️ by the OpenAir community · 2025</sub>


<sub>🌤️ Free internet for everyone. Breathe freely.</sub>

</div> ```
