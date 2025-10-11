# Use Case Diagram - Freelancer Platform

```mermaid
graph TB
    %% Actors
    Freelancer[Freelancer]
    Employer[Employer]
    Admin[Admin]
    System[System]

    %% Use Cases
    subgraph "Kimlik Doğrulama ve Profil Yönetimi"
        UC1[Hesap Oluştur]
        UC2[Giriş/Çıkış Yap]
        UC3[Profil Güncelle]
        UC4[Profil Görüntüle]
        UC5[Hesap Doğrula]
    end

    subgraph "Proje Yönetimi"
        UC6[Proje Oluştur]
        UC7[Projeleri Gözat]
        UC8[Proje Ara]
        UC9[Proje Detaylarını Görüntüle]
        UC10[Proje Güncelle]
        UC11[Proje Kapat]
        UC12[Proje İptal Et]
    end

    subgraph "Teklif Sistemi"
        UC13[Teklif Ver]
        UC14[Teklifleri Görüntüle]
        UC15[Teklif Kabul Et]
        UC16[Teklif Reddet]
        UC17[Teklif Geri Çek]
    end

    subgraph "İletişim"
        UC18[Mesaj Gönder]
        UC19[Mesajları Görüntüle]
        UC20[Mesajı Okundu İşaretle]
        UC21[Bildirim Gönder]
    end

    subgraph "Değerlendirme ve Puanlama"
        UC22[Değerlendirme Yaz]
        UC23[Değerlendirmeleri Görüntüle]
        UC24[Kullanıcı Puanla]
    end

    subgraph "Ödeme Sistemi"
        UC25[Ödeme İşle]
        UC26[İşlemleri Görüntüle]
        UC27[İade İşle]
    end

    subgraph "Kategori Yönetimi"
        UC28[Kategorileri Yönet]
        UC29[Kategoriye Göre Gözat]
    end

    subgraph "Analitik ve Raporlar"
        UC30[Panel Görüntüle]
        UC31[Rapor Oluştur]
        UC32[İstatistikleri Görüntüle]
    end

    %% Freelancer relationships
    Freelancer --> UC1
    Freelancer --> UC2
    Freelancer --> UC3
    Freelancer --> UC4
    Freelancer --> UC7
    Freelancer --> UC8
    Freelancer --> UC9
    Freelancer --> UC13
    Freelancer --> UC14
    Freelancer --> UC17
    Freelancer --> UC18
    Freelancer --> UC19
    Freelancer --> UC20
    Freelancer --> UC22
    Freelancer --> UC23
    Freelancer --> UC25
    Freelancer --> UC26
    Freelancer --> UC29
    Freelancer --> UC30
    Freelancer --> UC32

    %% Employer relationships
    Employer --> UC1
    Employer --> UC2
    Employer --> UC3
    Employer --> UC4
    Employer --> UC6
    Employer --> UC7
    Employer --> UC8
    Employer --> UC9
    Employer --> UC10
    Employer --> UC11
    Employer --> UC12
    Employer --> UC14
    Employer --> UC15
    Employer --> UC16
    Employer --> UC18
    Employer --> UC19
    Employer --> UC20
    Employer --> UC22
    Employer --> UC23
    Employer --> UC25
    Employer --> UC26
    Employer --> UC29
    Employer --> UC30
    Employer --> UC32

    %% Admin relationships
    Admin --> UC2
    Admin --> UC5
    Admin --> UC28
    Admin --> UC30
    Admin --> UC31
    Admin --> UC32
    Admin --> UC27

    %% System relationships
    System --> UC21
    System --> UC25
    System --> UC27

    %% Include relationships
    UC6 -.->|"Proje oluşturma kategori seçimini içerir"| UC29
    UC13 -.->|"Teklif verme proje detaylarını içerir"| UC9
    UC15 -.->|"Teklif kabul etme ödeme işlemini içerir"| UC25
    UC22 -.->|"Değerlendirme yazma puanlamayı içerir"| UC24

    %% Extend relationships
    UC7 -.->|"Projeleri gözatma arama özelliğini genişletir"| UC8
    UC18 -.->|"Mesaj gönderme bildirim özelliğini genişletir"| UC21
    UC25 -.->|"Ödeme işleme işlem görüntülemeyi genişletir"| UC26

    %% Styling
    classDef actor fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef usecase fill:#f3e5f5,stroke:#4a148c,stroke-width:1px
    classDef system fill:#fff3e0,stroke:#e65100,stroke-width:2px

    class Freelancer,Employer,Admin actor
    class UC1,UC2,UC3,UC4,UC5,UC6,UC7,UC8,UC9,UC10,UC11,UC12,UC13,UC14,UC15,UC16,UC17,UC18,UC19,UC20,UC21,UC22,UC23,UC24,UC25,UC26,UC27,UC28,UC29,UC30,UC31,UC32 usecase
    class System system
```

## Use Case Açıklamaları

### Kimlik Doğrulama ve Profil Yönetimi
- **Hesap Oluştur**: Yeni kullanıcılar e-posta doğrulaması ile hesap oluşturur
- **Giriş/Çıkış Yap**: Güvenli kimlik doğrulama sistemi
- **Profil Güncelle**: Kullanıcılar profil bilgilerini değiştirebilir
- **Profil Görüntüle**: Puanlar ve değerlendirmelerle genel profil görüntüleme
- **Hesap Doğrula**: Admin kullanıcı hesap doğrulama süreci

### Proje Yönetimi
- **Proje Oluştur**: İşverenler gereksinimlerle yeni projeler yayınlar
- **Projeleri Gözat**: Tüm mevcut projeleri görüntüle
- **Proje Ara**: Anahtar kelimeler, kategoriler, bütçe ile proje filtrele
- **Proje Detaylarını Görüntüle**: Detaylı proje bilgileri ve gereksinimler
- **Proje Güncelle**: Proje detaylarını değiştir (sadece işverenler)
- **Proje Kapat**: Projeyi tamamlandı olarak işaretle
- **Proje İptal Et**: Tamamlanmadan önce projeyi iptal et

### Teklif Sistemi
- **Teklif Ver**: Freelancerlar hizmetlerini ve fiyatlarını önerir
- **Teklifleri Görüntüle**: Bir proje için tüm teklifleri gör
- **Teklif Kabul Et**: İşverenler kazanan teklifi seçer
- **Teklif Reddet**: Belirli teklifleri reddet
- **Teklif Geri Çek**: Freelancerlar tekliflerini kaldırabilir

### İletişim
- **Mesaj Gönder**: Kullanıcılar arası doğrudan mesajlaşma
- **Mesajları Görüntüle**: Mesaj geçmişine erişim
- **Mesajı Okundu İşaretle**: Mesaj durumunu güncelle
- **Bildirim Gönder**: Sistem tarafından oluşturulan bildirimler

### Değerlendirme ve Puanlama
- **Değerlendirme Yaz**: Proje tamamlama değerlendirmeleri yayınla
- **Değerlendirmeleri Görüntüle**: Kullanıcı geri bildirimlerini ve puanlarını oku
- **Kullanıcı Puanla**: Sayısal puanlar ver (1-5 yıldız)

### Ödeme Sistemi
- **Ödeme İşle**: Finansal işlemleri yönet
- **İşlemleri Görüntüle**: Ödeme geçmişine erişim
- **İade İşle**: İptal edilen projeler için iadeleri işle

### Kategori Yönetimi
- **Kategorileri Yönet**: Admin proje kategorilerini oluşturur/günceller
- **Kategoriye Göre Gözat**: Kategoriye göre proje filtrele

### Analitik ve Raporlar
- **Panel Görüntüle**: Kullanıcıya özel analitik ve metrikler
- **Rapor Oluştur**: Admin raporlama yetenekleri
- **İstatistikleri Görüntüle**: Platform kullanım istatistikleri
