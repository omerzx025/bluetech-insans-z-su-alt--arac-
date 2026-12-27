# Karabük GM BlueTech — İnsansız Su Altı Aracı (ROV / AUV)

![TEKNOFEST 2026](https://img.shields.io/badge/TEKNOFEST%202026-%C4%B0nsans%C4%B1z%20Su%20Alt%C4%B1%20Sistemleri%20%C4%B0leri%20Kategori-0A66C2?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%205%20%7C%20Pixhawk%20PX4%20%7C%20ArduSub-2E7D32?style=flat-square)
![CAD](https://img.shields.io/badge/CAD-SolidWorks%20%7C%20CFD%20%7C%20ANSYS%20FEA-B71C1C?style=flat-square)
![Vision](https://img.shields.io/badge/Yaz%C4%B1l%C4%B1m-Python%20%7C%20OpenCV%20%7C%20EKF%20%7C%20MAVLink-F57C00?style=flat-square)

**Karabük GM BlueTech** takımı tarafından **TEKNOFEST 2026 İnsansız Su Altı Sistemleri Yarışması (İleri Kategori)** kapsamında geliştirilen çift araçlı (**Ana ROV / AUV + Mini ROV**) otonom ve uzaktan kumandalı su altı aracı projesinin mekanik CAD tasarımları, mühendislik analizleri, sistem mimarisi diyagramları ve Kritik Tasarım Raporu (KTR) dokümantasyonu.

> **📄 Kritik Tasarım Raporu (KTR):** Tüm mekanik hesaplamalar, enerji/sigorta analizleri, matematiksel EKF/VO modelleri, güvenlik ve risk yönetimi detayları için [TEKNOFEST_2026_Karabuk_GM_BlueTech_KTR.pdf](docs/TEKNOFEST_2026_Karabuk_GM_BlueTech_KTR.pdf) dosyasına ulaşabilirsiniz.

---

## Sistem Genel Bakış

Proje, açık alan otonom seyrüsefer görevlerini icra eden **Ana ROV (AUV)** ile dar alan ve boru içi gözlem görevleri için ana gövdeden servo aktüatörlü mekanizma ile ayrılabilen kompakt **Mini ROV** birimlerinden oluşan hiyerarşik bir mimariye sahiptir.

| Ana ROV (AUV) — SolidWorks Montaj Render | Mini ROV — Kompakt Gözlem Birimi |
| :---: | :---: |
| <img src="images/ana_rov.png" alt="Ana ROV CAD Render" width="460"/> | <img src="images/mini_rov.png" alt="Mini ROV CAD Render" width="460"/> |

### Temel Mühendislik Özellikleri

| Özellik | Ana ROV (AUV) | Mini ROV |
| :--- | :--- | :--- |
| **Görev Bilgisayarı** | Raspberry Pi 5 (8 GB RAM) | Raspberry Pi Zero 2 W |
| **Otopilot & Stabilizasyon** | Pixhawk PX4 2.4.8 (ArduSub, 6-DOF PID) | Pixhawk (ArduSub) + MPU6050 IMU |
| **İtki Sistemi** | 6× Lenta Marine G-350 (350kV, 2.60 kgf ileri / 1.93 kgf geri @16V) | 4× Lenta Marine G-350 (350kV) |
| **Motor Sürücüleri** | 6× BlueRobotics Basic ESC | 4× Basic ESC |
| **Güç Sistemi** | 16000 mAh 4S1P LiPo · Özgün BlueTech PDB · 60A Sigorta | Tattu 5000 mAh 4S1P LiPo · Özgün BlueTech PDB · 40A Sigorta |
| **Ortalama Akım / Görev Süresi** | 22,2 A (%40 güç) · ~34,5 dakika (%80 kapasite) | 14,3 A · ~16,7 dakika (%80 kapasite) |
| **Sensör Grubu** | Üst segment IMU, LIS3MDL Dijital Pusula, Bar 30 (300 m), 4× JSN-SR04T, AHT10, Sızıntı Sensörü | MPU6050 IMU, IMX462 Starvis Kamera |
| **Gövde & Sızdırmazlık** | ASA 3D Baskı Tam Kapalı Dış Kasa, HDPE Şase, Lenta Marine Alüminyum Tüp, Akrilik Pleksi, M10 Penetratör, NBR O-Ring & Epoksi | Özel Yapım Sızdırmaz Tüp, Kompakt Çerçeve |
| **Fiziksel Değerler (Ana ROV)** | Kütle: **10.450,56 g** · Hacim: **8.921,02 cm³** · Öz Kütle: **1,1714 g/cm³** (Yüzdürücü bloklarla nötr/hafif pozitif denge) | Ana araca entegre, servo aktüatörle bağımsız ayrılma |

---

## Mekanik Tasarım ve Mühendislik Analizleri

### Hacim Optimizasyonu ve Modüler İç Raf Sistemi

İkinci bir sızdırmaz tüp kullanımının getireceği ağırlık, sürüklenme ve maliyet artışını önlemek amacıyla; batarya, Raspberry Pi 5, Pixhawk, özgün güç dağıtım kartı (PDB), ESC'ler, LED sürücüleri, kamera ve sensörler tek bir alüminyum hazne içerisine **ASA filament ile 3D baskı olarak üretilen özgün modüler raf sistemi** ile yerleştirilmiştir. Alüminyum haznenin yüksek ısıl iletkenliği pasif soğutma sağlayarak termal yönetimi destekler.

<p align="center">
  <img src="images/ic_yerlesim_raf.png" alt="İç Yerleşim ve Modüler Raf Sistemi" width="760"/>
</p>

### CFD Akış ve Statik Yapısal (FEA) Analizler

- **Hidrodinamik (CFD) Analiz:** `1,5 m/s` sabit akış hızında yapılan simülasyonlarda üst kabuk formunun laminer akışı desteklediği ve gövde üzerinde akış ayrılması yaşanmadan ilerlediği doğrulanmıştır. En yüksek dinamik basınç kamera kubbesi ve aydınlatma bölgesinde **105.428 Pa** olarak tespit edilerek bağlantı ve sızdırmazlık elemanları bu yüke göre güçlendirilmiştir.
- **Statik Yapısal Analiz (ANSYS):** Kritik taşıyıcı bileşenler üzerinde yürütülen von-Mises eşdeğer gerilme analizinde maksimum gerilme **35,446 MPa**, maksimum toplam deformasyon ise **0,010277 mm** olarak hesaplanmıştır.

| CFD Akış Yörüngeleri (1,5 m/s) | Statik Yapısal Analiz (von-Mises Gerilme) |
| :---: | :---: |
| <img src="images/cfd_akis_analizi.png" alt="CFD Akış Analizi" width="460"/> | <img src="images/yapisal_analiz.png" alt="Statik Yapısal Analiz" width="460"/> |

---

## Elektronik Sistem Mimarisi

Enerji yönetimi, batarya ve sigorta hesaplamaları takım tarafından gerçekleştirilen **özgün yerli BlueTech Güç Dağıtım Kartı (PDB)** üzerinden sağlanır. Ana ROV ve Mini ROV'un güç, PWM, I2C, UART, USB ve Ethernet/Tether bağlantı mimarileri aşağıda verilmiştir.

| Ana ROV Elektronik Blok Şeması | Mini ROV Elektronik Blok Şeması |
| :---: | :---: |
| <img src="diagrams/ana_rov_sistem_semasi.png" alt="Ana ROV Sistem Şeması" width="460"/> | <img src="diagrams/mini_rov_sistem_semasi.png" alt="Mini ROV Sistem Şeması" width="460"/> |

---

## Otonom Navigasyon, Görüntü İşleme ve Kontrol Mimarisi

### 1. Hata Durumlu Genişletilmiş Kalman Filtresi (EKF) ve Görsel Odometri (VO)

Su altında GPS sinyalinin sönümlenmesi ve DVL/USBL akustik sistemlerinin yüksek maliyeti nedeniyle, **geri beslemeli EKF tabanlı kör seyrüsefer (Dead Reckoning)** ve **monoküler alt kamera tabanlı Görsel Odometri** mimarisi tasarlanmıştır:

- **EKF Sensör Füzyonu:** Yüksek frekanslı IMU verileri ile sürekli durum tahmini yapılırken; Görsel Odometri ($V_x, V_y$), Bar 30 hidrostatik basınç sensörü ($Z$) ve LIS3MDL dijital pusula ($\psi$) ölçümleri geldikçe hata vektörü geri beslenerek IMU kaynaklı kümülatif sürüklenme (drift) sıfırlanır.
- **Görsel Odometri Akışı:** `CLAHE` kontrast iyileştirme → `ORB` öznitelik çıkarımı → `KLT` optik akış takibi → Çift yönlü takip (*backtracking*), durağanlık kontrolü ve `RANSAC` ile aykırı değer temizliği → Epipolar geometri / Temel Matris hesabı → Nirengi (*triangulation*) ile metrik ölçeklendirme → EKF'ye yerel hız vektörü ($V_x, V_y$) aktarımı.

| EKF Tabanlı Seyrüsefer Mimarisi | Görsel Odometri (VO) Akış Şeması |
| :---: | :---: |
| <img src="diagrams/ekf_navigasyon_mimarisi.png" alt="EKF Navigasyon Mimarisi" width="400"/> | <img src="diagrams/visual_odometry_akis.png" alt="Visual Odometry Akış Şeması" width="520"/> |

### 2. Ana ROV – Mini ROV Görev Kontrol Akışı

Üst seviye görev bilgisayarı (Raspberry Pi 5 — Python, OpenCV, NumPy, PyMavlink, Rovpy) ile alt seviye otopilot (Pixhawk / ArduSub) arasında **MAVLink** protokolü üzerinden kapalı çevrim kontrol sağlanır. Başlangıç güvenlik taramasından otonom şerit takibine, Mini ROV ayrılmasından boru içi gözlem ve güvenli yüzeye çıkışa kadar tüm karar akışı aşağıda özetlenmiştir.

<p align="center">
  <img src="diagrams/gorev_kontrol_akisi.png" alt="Ana ROV - Mini ROV Kontrol ve Veri Akış Diyagramı" width="800"/>
</p>

### 3. OpenCV Şerit Takip ve Yer Kontrol İstasyonu (GCS)

- **Görüntü İşleme Hattı:** Ham görüntü `Gaussian Blur` filtresinden geçirilir, su altı ışık kırılmalarına karşı dayanıklı `HSV` renk uzayında eşiklenir, morfolojik temizleme sonrası en büyük konturun geometrik momentleriyle şerit merkezi ($C_x, C_y$) ve eksen sapması gerçek zamanlı hesaplanır.
- **Yer Kontrol İstasyonu:** Ana Ünite (AUV) ve Mini Ünite (ROV) için ayrı kontrol sekmeleri, canlı kamera akışı, derinlik/basınç/sıcaklık/batarya/sızıntı telemetrisi, aydınlatma şiddeti ayarı ve acil durum yüzeye çıkış fonksiyonu sunar.

| OpenCV Otonom Şerit Takip Çıktısı | Yer Kontrol İstasyonu Arayüzü (GCS) |
| :---: | :---: |
| <img src="images/serit_takip_opencv.png" alt="OpenCV Şerit Takip Çıktısı" width="420"/> | <img src="images/yer_kontrol_istasyonu.png" alt="Yer Kontrol İstasyonu Arayüzü" width="500"/> |

---

## Depo Yapısı

```text
.
├── README.md
├── .gitignore
├── docs/
│   └── TEKNOFEST_2026_Karabuk_GM_BlueTech_KTR.pdf   # Temizlenmiş 29 sayfalık Kritik Tasarım Raporu
├── images/
│   ├── ana_rov.png                                  # Ana ROV 3D CAD montaj renderı
│   ├── mini_rov.png                                 # Mini ROV 3D CAD görseli
│   ├── ic_yerlesim_raf.png                          # Modüler iç raf ve bileşen yerleşimi
│   ├── cfd_akis_analizi.png                         # 1,5 m/s CFD akış yörüngeleri analizi
│   ├── yapisal_analiz.png                           # ANSYS statik yapısal (von-Mises) analiz
│   ├── serit_takip_opencv.png                       # 5 aşamalı OpenCV şerit takip hattı
│   └── yer_kontrol_istasyonu.png                    # Yer Kontrol İstasyonu (GCS) arayüzü
├── diagrams/
│   ├── ana_rov_sistem_semasi.png                    # Ana ROV elektronik bağlantı blok şeması
│   ├── mini_rov_sistem_semasi.png                   # Mini ROV elektronik bağlantı blok şeması
│   ├── ekf_navigasyon_mimarisi.png                  # Geri beslemeli EKF seyrüsefer blok diyagramı
│   ├── visual_odometry_akis.png                     # Monoküler Görsel Odometri akış diyagramı
│   └── gorev_kontrol_akisi.png                      # Ana ROV – Mini ROV görev kontrol akışı
└── cad/                                             # Ana ROV SolidWorks parça (.SLDPRT) ve montaj (.SLDASM) dosyaları
```

### CAD Dosyalarının Açılması

- Ana ROV'un tüm parça ve alt montaj dosyaları `cad/` klasöründe bulunmaktadır.
- Tam montajı görüntülemek için SolidWorks ile **`cad/isa montaj.SLDASM`** dosyasını açınız.
- > **Not:** `cad/` klasöründeki dosya adları SolidWorks montaj referanslarının bozulmaması için orijinal halleriyle korunmuştur; parça veya alt montaj dosya adlarını değiştirmeyiniz.

---

## Takım Bilgileri

- **Takım Adı:** Karabük GM BlueTech
- **Yarışma:** TEKNOFEST 2026 — İnsansız Su Altı Sistemleri Yarışması (İleri Kategori)
- **Disiplinler:** Mekatronik Mühendisliği (Mekanik, Elektronik & Yazılım), Bilgisayar Mühendisliği (Yazılım & Görüntü İşleme), Endüstri Mühendisliği (Yönetim & Organizasyon)
