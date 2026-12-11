<img src="assets/kita.png" alt="KİTA uygulama simgesi" width="72" />

# KİTA · Gelişim Takip Defteri

KİTA, okul öncesi çocukların evdeki ve okuldaki gelişim gözlemlerini aynı dijital defterde buluşturur. Öğretmen sınıftaki gözlemini, veli evdeki gözlemini kaydeder. Aile ve okul, çocuğun gelişimini hafta hafta takip eder.

[Ürün sitesi](https://kitadefter.com/) · [Nasıl çalışır?](https://kitadefter.com/nasil-calisir) · [App Store](https://apps.apple.com/tr/app/ki-ta/id6819227083) · [Google Play](https://play.google.com/store/apps/details?id=com.kitadefter.kita)

## Haftalık gözlem

Öğretmen ve veli, haftanın konusuna göre kendi gözlemlerini ayrı ayrı kaydeder. İki kayıt aynı hafta altında yan yana görülebilir. Öğretmen ay sonunda değerlendirmesini yazar ve veli bu değerlendirmeyi defterden okur.

```mermaid
flowchart TB
    Hafta["Haftanın konusu"] --> Ogretmen["Öğretmen · sınıf gözlemi"]
    Hafta --> Veli["Veli · ev gözlemi"]
    Ogretmen --> Defter["Gelişim defteri · aynı haftanın iki kaydı"]
    Veli --> Defter
```

## Uygulamadan ekranlar

<p>
  <img src="assets/ogretmen-gozlemi.png" alt="Öğretmenin haftalık sınıf gözlemi çizelgesi" width="220" />
  <img src="assets/veli-gozlemi.png" alt="Velinin haftalık ev gözlemi çizelgesi" width="220" />
</p>

Kurum yöneticisi web panelinden sınıfları yönetir ve haftalık gözlem kayıtlarının tamamlanma durumunu izler.

<img src="assets/kurum-paneli.png" alt="Kurum yöneticisi panosunda sınıf sayıları ve haftalık çizelgenin tamamlanma durumu" width="760" />

Görseller örnek verilerle hazırlanmıştır.

## Sistem mimarisi

Mobil uygulama (Expo ve React Native) ile web paneli (React) ortak veri erişim katmanını kullanır. Bu sayede haftalık kayıtları okuma ve kaydetme işlemleri iki arayüzde aynı şekilde yürür. Kimlik doğrulama ve rol bazlı veri erişimi sunucu tarafında uygulanır.

```mermaid
flowchart TB
    Mobil["Mobil uygulama · Expo ve React Native"] --> Ortak["Ortak veri erişim katmanı"]
    Web["Web paneli · React"] --> Ortak
    Ortak --> Kimlik["Kimlik doğrulama"]
    Ortak --> API["Veri API'si"]
    API --> DB[("PostgreSQL · rol bazlı erişim")]
```

### Sınıf değişikliğinde gözlem geçmişi

Bir çocuk dönem içinde sınıf değiştirebilir. Sınıf ilişkileri tarih aralıklarıyla tutulduğu için önceki gözlemler ait oldukları dönem ve sınıf bağlamını korur. Yeni sınıftaki gözlemler aynı gelişim defterine eklenir.

KİTA kapalı kaynak bir üründür. Bu depo ürün tanıtımını ve mimari özeti içerir.
