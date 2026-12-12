<h1 align="center">SQL ile Kahve Dükkanı Operasyon ve Satış Analitiği</h1>

Kahve Dükkanı Operasyon Analitiği projesine hoş geldiniz! Bu depo (repository), bir kahve dükkanının işlem verileri üzerinde SQL tabanlı olarak gerçekleştirilen veri analizini sergilemektedir. Temel amaç, karar alma süreçlerini iyileştirmek için satış verilerinden uygulanabilir içgörüler elde etmektir. Analiz; gelir trendleri, müşteri davranışları, ürün performansı ve operasyonel verimlilik üzerine odaklanmaktadır.

---

## İçindekiler

- [Projeye Genel Bakış](#projeye-genel-bakış)
- [Veritabanı Şeması](#veritabanı-şeması)
- [Depo İçeriği](#depo-i̇çeriği)
- [Proje Hedefleri](#proje-hedefleri)
- [İçgörüler ve Öneriler](#i̇çgörüler-ve-öneriler)
- [Gelecek İyileştirmeler](#gelecek-i̇yileştirmeler)
- [Başlangıç](#başlangıç)
- [Lisans ve İletişim](#lisans-ve-i̇letişim)

---

## **Projeye Genel Bakış**

Bu proje, `Transactions` (İşlemler) tablosunda saklanan bir kahve dükkanına ait satış işlemlerini analiz eder. Temel içgörüler arasında toplam gelir, ziyaretçi sayıları, satış trendleri, ürün performansı ve mağaza düzeyinde analizler yer alır. Elde edilen bulgular; iş stratejilerine yön vermeyi, operasyonları optimize etmeyi ve müşteri deneyimini iyileştirmeyi amaçlamaktadır.

---

## **Veritabanı Şeması**

<p align="center">
    <img src="https://raw.githubusercontent.com/cmuratyildiz/Kahve-Dukkani-Operasyon-Analitigi/main/transactions_tablo_yapisi.jpg" alt="Transactions Tablo Yapısı">
</p>

---

## **Depo İçeriği**

* **`SQL_Kahve_Dukkani_Sorgulari.txt`**: Tablo oluşturma (`CREATE TABLE`) komutunu ve analiz için kullanılan tüm SQL sorgularını içerir.
* **`SQL_Kahve_Dukkani_Satis_Analizi.docx`**: Proje hedeflerinin, sorgu açıklamalarının ve stratejik çıkarımların yer aldığı detaylı analiz dokümanıdır.
* **`transactions_tablo_yapisi.jpg`**: `Transactions` tablosunun sütun adlarını, veri türlerini ve açıklamalarını özetleyen veri sözlüğü görselidir.

---

## **Proje Hedefleri**

1. **Gelir Analizi**: Toplam satışları, ortalama işlem değerlerini ve ortalama sipariş miktarlarını hesaplamak.  
2. **Ziyaretçi Trendleri**: En yoğun saatleri, yüksek performans gösteren günleri ve benzersiz ziyaretçi sayılarını belirlemek.  
3. **Mağaza Performansı**: Farklı mağaza konumlarındaki satış performansını karşılaştırmak.  
4. **Ürün İçgörüleri**: Ürün boyutu tercihlerini değerlendirmek ve en çok satan ürünleri belirlemek.  
5. **Kategori Katkısı**: Kategori bazlı satış dağılımını ve toplam gelire katkılarını analiz etmek.  
6. **Trendleri Görselleştirme**: Daha ileri düzey incelemeler için görselleştirmeye hazır veriler sağlamak.

---

## **İçgörüler ve Öneriler**

1. **Gelire Genel Bakış**: Genel iş performansını takip etmek için toplam geliri ve ortalama müşteri harcamasını analiz edin.  
2. **En Yoğun Dönemler**: Personel planlamasını ve stok dağılımını iyileştirmek için yoğun saatlerden ve yüksek performanslı günlerden elde edilen içgörüleri kullanın.  
3. **Mağaza Düzeyinde Performans**: Optimizasyon için düşük performans gösteren mağazalara, tekrarlanabilir stratejiler geliştirmek için ise yüksek performans gösteren mağazalara odaklanın.  
4. **Ürün Tercihleri**: Daha iyi envanter planlaması ve menü optimizasyonu için popüler ürünleri ve boyutları öne çıkarın.  
5. **Kategori Katkıları**: Pazarlama kaynaklarını kategori bazlı gelir katkılarına göre dağıtın.

---

## **Gelecek İyileştirmeler**

1. **Tahmine Dayalı Analiz**: Satış trendlerini öngörmek için makine öğrenmesi modelleri uygulamak.  
2. **Müşteri İçgörüleri**: Müşteri davranışlarını anlamak ve segmentlere ayırmak için demografik verileri entegre etmek.  
3. **Gerçek Zamanlı Gösterge Panelleri (Dashboard)**: Anlık içgörüler elde etmek için Tableau veya Power BI gibi görselleştirme araçlarından yararlanmak.

---

## **Başlangıç**

1. Depoyu (repository) bilgisayarınıza klonlayın:  
   ```bash
   git clone https://github.com/cmuratyildiz/Kahve-Dukkani-Operasyon-Analitigi.git
   ```
2. `SQL_Kahve_Dukkani_Sorgulari.txt` dosyasındaki örnek veritabanı şemasını tercih ettiğiniz SQL ortamına yükleyin.  
3. İçgörüleri keşfetmek için dosya içerisindeki analiz sorgularını çalıştırın.

---

## **Lisans ve İletişim**

Bu proje **MIT Lisansı** altında lisanslanmıştır — detaylar için `LICENSE` dosyasına göz atabilirsiniz.

Sorularınız, geri bildirimleriniz veya iş birlikleri için benimle iletişime geçebilirsiniz:

**Çağatay Murat YILDIZ (M.Sc)**  
[LinkedIn](https://www.linkedin.com/in/cmuratyildiz) | [GitHub](https://github.com/cmuratyildiz) | [Web](https://cmysoftware.com) | [Youtube](https://www.youtube.com/@cmysoftware)
