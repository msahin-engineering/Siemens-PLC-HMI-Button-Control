# Siemens PLC & HMI Buton Kontrol Uygulaması

## Proje Hakkında

Bu proje, Siemens TIA Portal V18 ortamında PLC ve HMI entegrasyonu kullanılarak geliştirilmiştir. Endüstriyel otomasyon sistemlerinde kullanılan JOG, START-STOP ve TOGGLE butonlarının çalışma prensipleri Ladder Diagram (LAD) programlama dili ile uygulanmıştır.

## Kullanılan Donanım ve Yazılımlar

- Siemens TIA Portal V18
- Siemens SIMATIC S7-1200
- CPU 1214C DC/DC/DC
- Siemens KTP700 Basic PN HMI
- Ladder Diagram (LAD)
- HMI Runtime Simulator

## Projenin Genel Görünümü

![PLC ve HMI Genel Görünümü](01_PLC_HMI_Genel_Gorunum.png)

## 1. Sistemin Başlangıç Durumu

Sistemin başlangıç durumunda tüm kontrol çıkışları pasif konumdadır.

![Başlangıç Durumu](02_Sistemin_Baslangic_Durumu.png)

## 2. START-STOP Buton Kontrolü

START butonuna basıldığında ilgili PLC çıkışı aktif olur. Mühürleme devresi sayesinde START butonu bırakıldığında da çıkış aktif kalmaya devam eder.

![START Butonu ve Mühürleme](03_Start_Butonu_Muhurleme.png)

STOP butonuna basıldığında mühürleme devresi kesilir ve ilgili çıkış pasif duruma geçer.

![STOP Butonu](05_Stop_Butonu_Cikis_Pasif.png)

## 3. TOGGLE (Invert) Buton Kontrolü

TOGGLE butonu, her basıldığında ilgili kontrol bitinin durumunu değiştirerek PLC çıkışının aktif veya pasif olmasını sağlar.

![TOGGLE Butonu](04_Toggle_Butonu_Aktif.png)

## 4. JOG Buton Kontrolü

JOG butonu, basılı tutulduğu süre boyunca ilgili çıkışı aktif eder. Buton bırakıldığında çıkış pasif duruma geçer.

Fiziksel JOG butonu ve HMI JOG butonu paralel olarak programlanmıştır. Böylece her iki buton üzerinden de aynı çıkış kontrol edilebilir.

![JOG Butonu](06_Jog_Butonu_Aktif.png)

## PLC Adres Tablosu

| Adres | Açıklama |
|---|---|
| %I0.0 | Fiziksel JOG butonu |
| %M10.0 | HMI JOG butonu |
| %M11.0 | HMI START butonu |
| %M11.1 | HMI STOP butonu |
| %M12.0 | HMI TOGGLE butonu |
| %Q0.0 | JOG kontrol çıkışı |
| %Q0.1 | START-STOP kontrol çıkışı |
| %Q0.2 | TOGGLE kontrol çıkışı |

## Proje Kapsamında Uygulanan Konular

- PLC ve HMI entegrasyonu
- Ladder Diagram programlama
- HMI ekran tasarımı
- HMI buton ve değişken konfigürasyonu
- Mühürleme devresi
- Anlık ve kalıcı çıkış kontrolü
- Fiziksel ve sanal buton kontrolü
- Simülasyon ve çevrim içi program izleme

## Proje Dosyası

TIA Portal V18 proje arşivine aşağıdaki bağlantıdan ulaşabilirsiniz.

[HMI Buton Kontrolleri - TIA Portal V18](HMI%20BUTON%20KONTROLLERI.zap18)

## Proje Geliştiricisi

**Mustafa ŞAHİN**

Elektrik-Elektronik Mühendisi

[GitHub Profilim](https://github.com/msahin-engineering)
