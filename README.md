# Mars Rover Control OS 🚀🔴

![Mars Rover Hero](https://images.unsplash.com/photo-1541873676-a18131494184?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80)

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()
[![ROS2](https://img.shields.io/badge/ROS2-Humble-blue.svg)]()
[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)]()
[![C++](https://img.shields.io/badge/C%2B%2B-17-blue.svg)]()
[![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20LTS-orange.svg)]()
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)]()
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-lightgrey.svg)]()
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)]()
[![Stargazers](https://img.shields.io/github/stars/bahattinyunus/Mars-Rover-Control-OS.svg)](https://github.com/bahattinyunus/Mars-Rover-Control-OS/stargazers)

</div>

---

## 🌌 Vizyon & Misyon: Kızıl Gezegenin Otonom Sınırlarını Keşfetmek

**Vizyonumuz**, insanlık için yeni bir yuva olma potansiyeli taşıyan Mars'ın en ücra ve en sarp bölgelerinde, hiçbir insan müdahalesine ihtiyaç duymadan milyarlarca kilometrelik mesafelerden yönetilebilen, tam otonom bir keşif ekosistemi yaratmaktır. Sadece bir yazılım değil, aynı zamanda kızıl tozlu fırtınaların ve ekstrem sıcaklık farklarının hüküm sürdüğü bu zorlu coğrafyada hayatta kalabilecek dijital bir sinir sistemi tasarlıyoruz. Bu vizyon, **Metal Yaka** felsefesiyle harmanlanmış; yapay zeka ve robotik sistemlerin en uç noktadaki uygulaması olarak, keşif görevlerinin hem güvenliğini hem de bilimsel verimliliğini maksimize etmeyi hedefler.

**Misyonumuz**, modern robotik biliminin temeli olan ROS2 standartlarını temel alarak; yüksek hata toleranslı, gerçek zamanlı işletim kabiliyetine sahip ve her geçen gün kendi hatalarından öğrenebilen modüler bir kontrol mimarisi inşa etmektir. Mars yüzeyinde karşılaşılacak öngörülemez engelleri aşmak için en gelişmiş CV (Computer Vision) ve SLAM algoritmalarını harmanlıyor, düşük bant genişlikli ve yüksek gecikmeli derin uzay haberleşme protokollerini optimize ediyoruz. Amacımız, Mars Rover araçlarını sadece birer makine olmaktan çıkarıp, otonom kararlar verebilen dijital birer kaşife dönüştürmektir. **Biz sadece kod yazmıyoruz; insanlığın geleceğini Mars toprağına nakşediyoruz.**

---

## 🏗️ Mimari ve Teknik Altyapı: Modüler Yazılımın Gücü

Mars Rover Control OS, klasik monolitik yapıların aksine, tamamen **modüler mikroservis mimarisi** (Node-based architecture) üzerine kurgulanmıştır. Bu yaklaşım, sistemin bir parçasında (örneğin bir sensör hatası) meydana gelebilecek bir problemin, tüm sistemin çökmesini engellemesini sağlar (Fault Isolation). Her modül, birbirleriyle ROS2'nin sunduğu asenkron ve yüksek performanslı DDS (Data Distribution Service) katmanı üzerinden haberleşir.

### 🧠 Otonom Karar Mekanizması (Decision Logic)

```mermaid
graph TD
    subgraph "Perception Layer"
        Sensors["Sensor Input (LiDAR/Stereo)"] --> Fusion["Extended Kalman Filter (EKF)"]
        Fusion --> State["State Estimation (Pose/Vel)"]
    end

    subgraph "Intelligence Layer"
        State --> Planner["Global Path Planner (Hybrid A*)"]
        Planner --> Check["Obstacle Check (Costmap)"]
        Check -->|Safe| Local["Local Planner (DWA)"]
        Check -->|Hazard| Retry["Path Recalculation"]
        Retry --> Planner
    end

    subgraph "Execution Layer"
        Local --> PID["PID Velocity Controller"]
        PID --> Motors["Motor Drivers (PWM)"]
        Motors --> Feedback["Encoder Feedback"]
        Feedback --> Fusion
    end

    style Perception Layer fill:#f9f,stroke:#333,stroke-width:2px
    style Intelligence Layer fill:#bbf,stroke:#333,stroke-width:2px
    style Execution Layer fill:#dfd,stroke:#333,stroke-width:2px
```

---

## ⚙️ Temel Modüller ve Teknik Derinlik

Sistemimiz, karmaşık problemleri daha küçük ve yönetilebilir parçalara bölen dört ana sütun üzerine oturmaktadır:

*   **🕹️ Navigasyon (Advanced Navigation System):** Sadece "gitmek" değil, "en güvenli ve verimli şekilde gitmek" üzerine odaklanır. Hibrit A* ve DWA (Dynamic Window Approach) algoritmalarını kullanarak, hem küresel rota planlamasını hem de anlık sensör verilerine dayalı yerel manevraları koordine eder.
*   **eye Algılama (Neural Perception Engine):** Stereo kameralardan gelen derinlik bilgisi ile LiDAR'dan gelen nokta bulutlarını (Point Cloud) birleştirir (Sensor Fusion). Bu sayede, kayalıklar ve kum tuzakları gibi tehlikeler 360 derece kapsama alanı ile tespit edilir.
*   **⚙️ Kontrol (Precision Control & Actuation):** Tekerleklerin kayma oranını (Slip Ratio) analiz eden gelişmiş PID ve Model Öngörülü Kontrol (MPC) sistemlerini içerir.
*   **📡 İletişim (Deep Space Telemetry & Comms):** Uzay iletişimindeki yüksek gecikme (latency) ve veri kaybı risklerini simüle eden, DTN (Delay-Tolerant Networking) protokollerini kullanan özel bir servisdir.

---

## 📊 Sistem Sağlığı ve Gözlemlenebilirlik (Observability)

Gezegenler arası bir görevde "gözden kaçan" bir hata, görevin sonu demektir. Bu nedenle Mars Rover Control OS, derinlemesine bir telemetri ve loglama sistemine sahiptir:

| Metrik | İzleme Yöntemi | Kritik Eşik | Aksiyon |
| :--- | :--- | :--- | :--- |
| **CPU Load** | `top` / ROS Diagnostic | > 85% | Hizmet önceliklendirme |
| **Comm Latency** | Heartbeat Timing | > 1200s | Otonom Güvenli Mod (Safe Mode) |
| **Battery Level** | Telemetry Packet | < 15% | Güneş paneli yönlendirme |
| **Slip Ratio** | Encoder vs IMU Fusion | > 30% | Çekiş kontrolü (Traction Ctrl) |

---

## 📂 Proje Yapısı: Endüstriyel Düzen

```
Mars-Rover-Control-OS/
├── src/                # Kritik kaynak kodların merkezi
│   ├── control/        # Kinematik modeller, PID kontrolörler ve sürüş logic'i
│   ├── navigation/     # SLAM, maliyet haritaları (costmaps) ve rota planlayıcılar
│   ├── perception/     # OpenCV tabanlı görüntü işleme ve LiDAR veri işleme
│   ├── comms/          # Telemetri, komut ayrıştırıcı (parser) ve haberleşme protokolleri
│   └── interfaces/     # Donanım Soyutlama Katmanı (Hardware Abstraction Layer - HAL)
├── config/             # Parametre yönetimi (YAML) ve robot konfigürasyonları
├── docs/               # Teknik dökümanlar, API dökümantasyonu ve mimari çizimler
├── scripts/            # CI/CD scriptleri, Docker container yönetimi ve kurulum araçları
├── tests/              # Birim (Unit), integration ve donanım-içinde-yazılım (HIL) testleri
├── LICENSE             # MIT Lisansı - Açık kaynak topluluğuna katkı
└── README.md           # Proje ana dökümantasyonu
```

---

## 🚀 Profesyonel Kurulum ve Geliştirme Ortamı

Bu yazılımın stabil çalışabilmesi için standart bir Linux (Ubuntu 22.04 LTS) ortamı ve ROS2 Humble sürümü önerilmektedir.

### 🐳 Docker ile Hızlı Başlangıç

Eğer sisteminizde ROS2 yüklü değilse, Docker konteynerımız ile saniyeler içinde geliştirme ortamına sahip olabilirsiniz:

```bash
# Docker imajını çekin
docker pull bahattinyunus/mars-rover-os:latest

# Konteynerı başlatın
docker run -it --name rover_dev bahattinyunus/mars-rover-os
```

### 🛠️ Manuel Kurulum

1.  **Repo Klonlama:**
    ```bash
    git clone https://github.com/bahattinyunus/Mars-Rover-Control-OS.git
    cd Mars-Rover-Control-OS
    ```

2.  **Bağımlılık Yükleme:**
    ```bash
    ./scripts/install_deps.sh
    ```

3.  **Derleme & Kaynak Kullanımı:**
    ```bash
    colcon build
    source install/setup.bash
    ```

---

## 🧑‍💻 Geliştirici Bilgileri: Mimarın Notu

Bu proje, robotik sistemlerin geleceğine olan tutkuyla harmanlanmış, IT mimarisi ile fiziksel dünyayı birleştiren bir vizyonun eseridir. **Uzay, insan zekasının nihai sınırıdır; otonom sistemler ise bu sınırı aşacak olan kanatlarımızdır.**

<div align="center">

**[Bahattin Yunus Çetin]**
*IT Architect & Robotics Engineer Candidate*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profil-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/bahattinyunus/)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolyo-black?style=for-the-badge&logo=github)](https://github.com/bahattinyunus)
[![Email](https://img.shields.io/badge/Email-İletişim-red?style=for-the-badge&logo=gmail)](mailto:bahattinyunuscetin@gmail.com)

</div>

---

## 🤝 Katkıda Bulunma ve Komünite

Dünya dışı bir işletim sistemi inşa etmek, kolektif bir çaba gerektirir. Lütfen başlamadan önce `CONTRIBUTING.md` dosyasını okuyun ve "Pull Request" göndermekten çekinmeyin.

## 📄 Lisans

Bu yazılım, topluluğun gücüne inanılarak **MIT Lisansı** altında özgürce paylaşılmaktadır.

---
<div align="center">
  <sub>Built with ❤️ for Space Exploration in Trabzon, Of.</sub>
</div>
ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>Mars Rover Control OS — YAZILIM MİMARİSİ</h3>

<p>
  <i>Sağlam, ölçeklenebilir ve geleceğe hazır yazılım mimarisi için geliştirildi.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/Mars-Rover-Control-OS#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-YAZILIM%20M%C4%B0MAR%C4%B0S%C4%B0-C8102E?style=for-the-badge" alt="PROJECT FOCUS: YAZILIM MİMARİSİ" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/Mars-Rover-Control-OS#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
