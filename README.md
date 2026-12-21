<div id="türkçe"></div>

<p align="center">
  <a href="#_">
    <img src="https://raw.githubusercontent.com/lastparody/OPENGATE/main/.github/images/logo.svg" width="320" alt="OpenGate Logo">
  </a>
</p><br>

<p align="center">
  <a href="https://ozkantanrikulu.com" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Powered%20by-ÖZKAN%20TANRIKULU-7c3aed?style=plastic" alt="Powered by ÖZKAN TANRIKULU"></a>&nbsp;&nbsp;<a href="https://github.com/lastparody/opengate/releases"><img src="https://img.shields.io/badge/version-1.1-e94560?style=plastic" alt="Version"></a>&nbsp;&nbsp;<a href="https://github.com/lastparody/opengate/releases"><img src="https://img.shields.io/badge/Windows-10%2F11-0078d7?style=plastic&logo=windows" alt="Windows"></a>&nbsp;&nbsp;<a href="https://github.com/lastparody/opengate/releases"><img src="https://img.shields.io/badge/macOS-14.0+%20Apple%20Silicon-000000?style=plastic&logo=apple&logoColor=white" alt="macOS"></a>&nbsp;&nbsp;<a href="https://github.com/lastparody/opengate/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Proprietary-9b59b6?style=plastic" alt="License"></a>
</p>

<p align="center">
  <b>🇹🇷 Türkçe</b> &nbsp;|&nbsp; <a href="#english">🇬🇧 English</a>
</p><br>

---

## OpenGate Nedir?

**OpenGate**, internet servis sağlayıcılarının ve kısıtlayıcı ortak ağların uyguladığı DPI tabanlı derin paket inceleme engellerini ve DNS sansürünü aşmak için geliştirilmiş, **Windows** ve **macOS** üzerinde yerel olarak çalışan yüksek performanslı bir masaüstü uygulamasıdır.

Klasik VPN servislerinin aksine trafiğinizi uzak bir sunucuya göndermez; tüm işlemleri doğrudan kendi bilgisayarınızda çalışan hafif Go çekirdeği üzerinde gerçekleştirir. Bu sayede **hız kaybı yaşatmaz, ping yükseltmez, çekirdek sürücüsü veya yönetici izni gerektirmez** ve teknik bilgiye ihtiyaç duymadan tek butonla çalışır.

---

## Öne Çıkan Özellikler

- **HTTPS ve HTTP İçin Çok Katmanlı DPI Atlatma** — Akıllı paket ve kayıt parçalama yöntemleriyle hem şifreli HTTPS hem de standart HTTP bağlantılarındaki alan adı engellerini kaynağında etkisiz hale getirir.
- **Site Bazlı Akıllı Önbellek** — Her site için en hızlı çalışan bağlantı yöntemini otomatik olarak bulup hatırlar; sonraki sekme açılışlarında bekleme yaratmaz.
- **Engel Tanımayan DNS-over-HTTPS** — DNS sorgularını HTTPS üzerinden şifreler. Kafe, otel veya kampüs gibi ortak Wi-Fi ağlarında belirli DNS sunucuları engellenmiş olsa bile şifreli bağlantıyı bozmadan çalışan güvenli DNS sağlayıcısına otomatik geçiş yapar.
- **Sürücüsüz ve Güvenli Mimari** — Bilgisayarınıza sanal ağ kartı veya çekirdek sürücüsü kurmaz; oyunların anti-cheat koruma sistemleriyle çakışmaz.
- **İstisnalar** — Bankacılık siteleri, kurum içi adresler veya seçtiğiniz alan adı ve IP adreslerini filtreleme dışı bırakarak doğrudan yerel ağınız üzerinden geçirmenizi sağlar.
- **Kesintisiz Ağ Takibi ve Otomatik Kurtarma** — Mevcut proxy ayarlarınızı yedekleyip çıkışta eski haline döndürür. Uygulama beklenmedik şekilde kapansa bile koruma mekanizması internet ayarlarınızı otomatik onarır; Wi-Fi, Hotspot ve uyku/uyanma geçişlerine anında uyum sağlar.
- **Proxy Yayın İstasyonu** — Bilgisayarınızı yerel bir geçiş noktasına dönüştürerek aynı Wi-Fi ağındaki telefon, tablet, akıllı TV veya konsolların da korumadan yararlanmasını sağlar.
- **Çoklu Dil Desteği** — Türkçe, İngilizce, Almanca, Fransızca ve İspanyolca arayüz desteği sunar.

---

## Performans

OpenGate, arka planda varlığını hissettirmeyecek kadar düşük kaynak tüketimiyle çalışacak şekilde optimize edilmiştir.

| Metrik | Değer |
|--------|-------|
| Boşta CPU Kullanımı | <%0,1 |
| Bellek Yönetimi | Şişme yapmayan sabit ve sınırlı önbellek |
| Pil Etkisi | Minimal, olay odaklı uyku mimarisi |
| İndirme ve Yayın Hızı | Bant genişliği kısıtlaması olmadan tam hat hızı |
| İlk Bağlantı Kurulumu | Yalnızca ilk el sıkışmada +10–100 ms |

> Paket parçalama işlemi yalnızca yeni bir bağlantının ilk kurulum anında milisaniyelik bir işlem yapar. Bağlantı kurulduktan sonraki tüm video, indirme ve veri akışı hiçbir hız düşüşü olmadan doğrudan kendi internet hızınızda devam eder.

---

## Kurulum

### macOS Apple Silicon
OpenGate, Apple tarafından güvenlik taramalarından geçirilmiş ve onaylanmış **Apple Notarized** sertifikalı güvenilir bir yazılımdır.

1. En güncel macOS sürümünü [Releases](https://github.com/lastparody/opengate/releases) sayfasından indirin.
2. İndirdiğiniz **.dmg** dosyasına çift tıklayarak açın.
3. Açılan penceredeki **OpenGate** simgesini **Uygulamalar** klasörüne sürükleyip bırakın.
4. Uygulamalar klasöründen OpenGate'i başlatın.

### Windows
1. En güncel Windows kurulum dosyasını [Releases](https://github.com/lastparody/opengate/releases) sayfasından indirin.
2. İndirdiğiniz kurulum sihirbazını çalıştırın ve ekrandaki adımları tamamlayın.
3. Masaüstü kısayolundan veya Başlat menüsünden OpenGate'i açarak hemen kullanmaya başlayın.
---

## Kullanım

1. **OpenGate** uygulamasını çalıştırın.
2. Korumayı başlatmak için ana ekrandaki **kalkan simgesine** tıklayın.
3. Simge yeşil renge döndüğünde güvenli DNS ve DPI koruması aktif hale gelmiştir.
4. Kapatmak istediğinizde tekrar kalkan simgesine tıklamanız yeterlidir; tüm ağ ayarlarınız otomatik olarak eski haline döner.

---

## Ayarlar

| Ayar | Açıklama |
|------|----------|
| **Yerel Ağ Geçidi** | Bypass çekirdeğinin dinlediği yerel IP adresi, varsayılan `127.0.0.1` |
| **Bağlantı Portu** | Yerel bağlantı portu, varsayılan `9090` |
| **Güvenli DNS DoH** | DNS sorgularını HTTPS üzerinden şifreler; varsayılan Cloudflare DoH ile birlikte hazır sağlayıcı listesi ve özel adres desteği sunar |
| **DNS Adresi** | Standart DNS modunda kullanılacak sunucu adresi, varsayılan `8.8.8.8` |
| **IPv4 Öncelikli Erişim** | Maksimum bağlantı kararlılığı için DNS çözümlemesini IPv4 üzerine sabitler |
| **Ağ Kapsam Modu** | Otomatik sistem geneli **Tüm Ağ** veya manuel **Uygulama Bazlı** çalışma modu |
| **İstisnalar** | Belirlediğiniz site ve IP adreslerini OpenGate dışına alarak doğrudan geçirir |
| **Proxy Yayın İstasyonu** | Korumayı aynı yerel ağdaki telefon, tablet, televizyon ve konsollarla paylaşır |
| **Oturum Açıldığında Başlat** | Bilgisayar açıldığında OpenGate'i otomatik başlatır |
| **Açılışta Etkinleştir** | Uygulama açıldığında korumayı otomatik olarak devreye alır |

---

## SSS

**❓ OpenGate bir VPN midir, internetimi yavaşlatır mı?**
- Hayır, OpenGate bir VPN değildir. Trafiğinizi başka bir ülkedeki sunucular üzerinden dolaştırmaz; doğrudan kendi bağlantınız üzerinden çalışır. Bu nedenle indirme hızınız düşmez ve bant genişliğiniz kısıtlanmaz.

**❓ Bilgisayarımın şarjını veya işlemcisini yorar mı?**
- Hayır. Arka plandaki çekirdek tamamen olay odaklı çalışır; veri akışı yokken işlemci tüketimi **%0,01**'in altına iner ve bellek kullanımı otomatik olarak sınırlandırılır.

**❓ Kafe, otel ve okul gibi ortak Wi-Fi ağlarında çalışır mı?**
- Evet. Standart DNS portlarının veya popüler DNS IP'lerinin engellendiği ortak ağlarda OpenGate alternatif şifreli DoH kanallarını otomatik olarak devreye sokarak bağlantıyı kurar.

**❓ Bankacılık siteleri gibi bazı adreslerin OpenGate'ten geçmesini istemiyorsam ne yapmalıyım?**
- **Ayarlar → İstisnalar** bölümünden ilgili alan adını, örneğin `garantibbva.com.tr` şeklinde eklemeniz yeterlidir. Bu adreslere giden trafik doğrudan normal ağınız üzerinden iletilir.

**❓ Aynı ağdaki telefonumda veya diğer cihazlarımda kullanabilir miyim?**
- Evet. Ayarlardan **Proxy Yayın İstasyonu** seçeneğini açın ve ekranda gösterilen yerel IP ile port bilgisini diğer cihazınızın Wi-Fi proxy ayarlarına girin.

**❓ Verilerim veya girdiğim siteler kayıt altına alınıyor mu?**
- Hayır. OpenGate %100 kendi cihazınızda yerel olarak çalışır; hiçbir harici sunucuya trafik veya kullanım verisi gönderilmez.

---

## Lisans

Bu yazılım kapalı kaynaklı bir projedir. Kullanım koşullarının tamamı için [LICENSE](https://github.com/lastparody/opengate/blob/main/LICENSE) dosyasını inceleyebilirsiniz.

<br><br>
<hr style="height:6px; border:none; color:#333; background-color:#333;">
<br><br>

<div id="english"></div>

<p align="center">
  <a href="#_">
    <img src="https://raw.githubusercontent.com/lastparody/OPENGATE/main/.github/images/logo.svg" width="320" alt="OpenGate Logo">
  </a>
</p><br>

<p align="center">
  <a href="https://ozkantanrikulu.com" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Powered%20by-OZKAN%20TANRIKULU-7c3aed?style=plastic" alt="Powered by OZKAN TANRIKULU"></a>&nbsp;&nbsp;<a href="https://github.com/lastparody/opengate/releases"><img src="https://img.shields.io/badge/version-1.1-e94560?style=plastic" alt="Version"></a>&nbsp;&nbsp;<a href="https://github.com/lastparody/opengate/releases"><img src="https://img.shields.io/badge/Windows-10%2F11-0078d7?style=plastic&logo=windows" alt="Windows"></a>&nbsp;&nbsp;<a href="https://github.com/lastparody/opengate/releases"><img src="https://img.shields.io/badge/macOS-14.0+%20Apple%20Silicon-000000?style=plastic&logo=apple&logoColor=white" alt="macOS"></a>&nbsp;&nbsp;<a href="https://github.com/lastparody/opengate/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Proprietary-9b59b6?style=plastic" alt="License"></a>
</p>

<p align="center">
  <a href="#türkçe">🇹🇷 Türkçe</a> &nbsp;|&nbsp; <b>🇬🇧 English</b>
</p><br>

---

## What is OpenGate?

**OpenGate** is a native desktop application for **Windows** and **macOS** built to bypass ISP Deep Packet Inspection restrictions and DNS censorship effortlessly.

Unlike traditional VPNs, OpenGate never routes your traffic through remote third-party servers. Everything runs locally on your own machine through a lightweight, high-performance Go engine, delivering **zero bandwidth throttling, no added server latency, no kernel drivers or administrator privileges required**, and a clean one-click interface anyone can use.

---

## Key Features

- **Multi-Layered DPI Bypass for HTTPS and HTTP** — Neutralizes hostname and packet inspection across both encrypted HTTPS and plain HTTP connections using adaptive packet and TLS record splitting.
- **Smart Per-Site Caching** — Automatically discovers and remembers the fastest working bypass method for each domain so subsequent tabs open instantly.
- **Block-Resistant DNS-over-HTTPS** — Encrypts all DNS lookups over HTTPS. Even on restrictive public, cafe, hotel, or campus Wi-Fi networks that block popular DNS IPs, OpenGate automatically fails over to reachable encrypted DoH endpoints without ever leaking unencrypted DNS queries.
- **Driverless & Anti-Cheat Friendly** — Operates purely in user space without installing virtual adapters or kernel drivers.
- **Exceptions** — Exclude banking portals, local intranets, or specific domains and IP addresses so they connect directly without passing through OpenGate.
- **Seamless Network Switching & Crash Recovery** — Backs up your existing proxy configuration and restores it cleanly on exit. A zero-CPU safety guard automatically restores network settings even after an unexpected shutdown, while adapting smoothly to Wi-Fi, Hotspot, and sleep/wake transitions.
- **Proxy Broadcast Station** — Share DPI protection with phones, tablets, smart TVs, and consoles on the same local network.
- **Multi-Language Interface** — Available in English, Turkish, German, French, and Spanish.

---

## Performance

OpenGate is engineered for minimal system footprint and continuous background operation.

| Metric | Value |
|--------|-------|
| Idle CPU Usage | <0.1% |
| Memory Footprint | Bounded, self-cleaning caches with zero memory bloat |
| Battery Impact | Negligible, event-driven idle architecture |
| Download & Streaming Speed | 100% full line speed with no bandwidth cap |
| Initial Handshake Overhead | +10–100 ms on initial handshake only |

> Packet splitting only applies during the initial handshake of a new connection. Once connected, all downloads, streams, and browsing traffic flow at your full native internet speed.

---

## Installation

### macOS Apple Silicon
OpenGate is signed and **Apple Notarized** for verified security on macOS.

1. Download the latest macOS `.dmg` from the [Releases](https://github.com/lastparody/opengate/releases) page.
2. Double-click the downloaded **.dmg** file to open it.
3. Drag **OpenGate** into your **Applications** folder.
4. Launch **OpenGate** from Applications and start using it right away.

### Windows
1. Download the latest Windows setup installer from the [Releases](https://github.com/lastparody/opengate/releases) page.
2. Run the downloaded installer and complete the setup wizard.
3. Launch **OpenGate** from your desktop shortcut or the Start Menu and start using it right away.

---

## How to Use

1. Launch **OpenGate**.
2. Click the **shield icon** to activate protection.
3. Once the icon turns green, encrypted DNS and DPI bypass are active.
4. Click the shield icon again anytime to disconnect and automatically restore your original network settings.

---

## Settings

| Setting | Description |
|---------|-------------|
| **Local Network Gateway** | Local IP address bound by the bypass core, default `127.0.0.1` |
| **Connection Port** | Local port used by the bypass core, default `9090` |
| **Secure DNS DoH** | Encrypts DNS queries over HTTPS; defaults to Cloudflare DoH with built-in presets and custom URL support |
| **DNS Address** | Resolver IP used in standard DNS mode, default `8.8.8.8` |
| **IPv4 Priority Access** | Locks DNS resolution to IPv4 for maximum connection stability |
| **Network Scope Mode** | Switch between automatic **System-Wide** proxy mode and manual **Application-Based** mode |
| **Exceptions** | Domains and IP addresses that bypass OpenGate and connect directly |
| **Proxy Broadcast Station** | Share OpenGate protection with other devices on your local network |
| **Launch at Login** | Automatically launch OpenGate when you sign in |
| **Activate on Startup** | Automatically connect the protection core when the app opens |

---

## FAQ

**❓ Is OpenGate a VPN? Will it slow down my internet?**
- No. OpenGate is not a VPN and does not route your traffic through external servers. Once a connection is established, all data transfers run directly at your full native internet speed.

**❓ Does it drain my battery or CPU?**
- No. The Go engine is event-driven and sleeps when idle, keeping normal CPU usage below **0.01%** with bounded memory caches.

**❓ Does it work on cafe, hotel, and campus public Wi-Fi networks?**
- Yes. OpenGate automatically routes around blocked DNS ports and blackholed DNS IPs using resilient encrypted DoH failover.

**❓ Can I exclude specific websites like online banking?**
- Yes. Add any domain or IP address under **Settings → Exceptions**, and traffic to those destinations will connect directly without filtering.

**❓ Can I use it on my phone or other devices on the same Wi-Fi?**
- Yes. Enable **Proxy Broadcast Station** in Settings and enter the displayed local IP and port into the target device's manual Wi-Fi proxy configuration.

**❓ Is my browsing traffic logged?**
- No. OpenGate runs 100% locally on your device. Zero browsing or usage data is ever collected or sent to any external server.

---

## License

This software is proprietary. Please see [LICENSE](https://github.com/lastparody/opengate/blob/main/LICENSE) for full terms and conditions.

---

<p align="center">
  2026 <a href="https://ozkantanrikulu.com">Özkan Tanrıkulu</a> © OpenGate All Rights Reserved
  <br><a href="mailto:ozkantanrikulu98@gmail.com">ozkantanrikulu98@gmail.com</a>
</p>
