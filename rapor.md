# staj-raporu
# Araştırma Raporu

## 1. Giriş

Bu rapor kapsamında staj süresi boyunca edinilen bilgi ve deneyimler sistematik bir şekilde derlenmiş ve analiz edilmiştir. Hazırlanan raporda yalnızca öğrenilen konulara yer verilmemiş, aynı zamanda gerçekleştirilen uygulamalar ve bu uygulamalardan elde edilen çıktılar da belgelenmiştir. Çalışma boyunca PostgreSQL, Oracle ve MySQL üzerinde gerçekleştirilen uygulamalar karşılaştırmalı olarak incelenmiş, verimlilik ve kullanım kolaylığı bakımından değerlendirilmiştir.

## 2. PostgreSQL Üzerinde Yapılan Çalışmalar

### 2.1 Örnek Kodlar

PostgreSQL üzerinde temel tablo oluşturma, veri ekleme, güncelleme ve silme işlemlerine yönelik sorgular geliştirilmiştir. Ayrıca çoklu tablo sorguları, JOIN yapıları, alt sorgular ve GROUP BY ifadeleri kullanılarak veri analizi gerçekleştirilmiştir.

### 2.2 Trigger Geliştirmeleri

Belirli tablolar üzerinde gerçekleşen ekleme, güncelleme ve silme işlemleri sonrasında otomatik olarak log kayıtları oluşturan trigger’lar geliştirilmiştir. Bu sayede veritabanında yapılan işlemlerin izlenebilirliği artırılmıştır.

### 2.3 Fonksiyon Geliştirmeleri

PL/pgSQL dili kullanılarak çeşitli kullanıcı tanımlı fonksiyonlar yazılmıştır. Örnek olarak, tarih hesaplamaları yapan fonksiyonlar ve belirli kurallara göre otomatik ID üreten fonksiyonlar geliştirilmiştir.

### 2.4 İndeksleme Testleri

Veritabanı performansını ölçmek amacıyla farklı indeks türleri (B-Tree, Hash) üzerinde testler yapılmıştır. Karmaşık sorguların indeksli ve indekssiz çalıştırılmaları karşılaştırılmış ve indeksleme sayesinde elde edilen performans artışı analiz edilmiştir.

### 2.5 Yedekleme ve Geri Yükleme Senaryoları

pg\_dump ve pg\_restore araçları kullanılarak tam ve kısmi yedekleme senaryoları hazırlanmıştır. Bu uygulamalar sayesinde veritabanı güvenliğinin sağlanmasına yönelik süreçler test edilmiştir.

## 3. Oracle Üzerinde Yapılan Çalışmalar

Oracle üzerinde PL/SQL kullanılarak prosedürler ve fonksiyonlar yazılmıştır. PostgreSQL ile karşılaştırıldığında veri tipleri, transaction yönetimi ve performans farklılıkları gözlemlenmiştir. Oracle’ın kapalı kaynak yapısı nedeniyle yönetim ve optimizasyon süreçlerinde farklı yaklaşımların benimsendiği değerlendirilmiştir.

## 4. MySQL Üzerinde Yapılan Çalışmalar

MySQL Workbench aracı kullanılarak tablo tasarımları ve sorgular gerçekleştirilmiştir. PostgreSQL ile kıyaslandığında indeksleme yapısı, foreign key yönetimi ve transaction işleme mekanizmalarında farklılıklar tespit edilmiştir. Özellikle kullanım kolaylığı bakımından MySQL’in basit senaryolar için tercih edilebilir olduğu sonucuna ulaşılmıştır.

## 5. Karşılaştırmalı Analiz

Üç farklı veritabanı yönetim sistemi belirli ölçütler çerçevesinde karşılaştırılmıştır. Karşılaştırma aşağıdaki tabloda özetlenmiştir:

| Özellik             | PostgreSQL        | Oracle     | MySQL     |
| ------------------- | ----------------- | ---------- | --------- |
| Açık Kaynak         | Evet              | Hayır      | Evet      |
| PL/SQL Desteği      | Yok               | Evet       | Kısmen    |
| Genişletilebilirlik | Yüksek            | Orta       | Orta      |
| Performans          | Yüksek            | Çok Yüksek | Orta      |
| Yedekleme Araçları  | pg\_dump, restore | RMAN       | mysqldump |

Hazırlanan grafiklerde ise indeksleme performans farkları, yedekleme süreleri ve sorgu cevap süreleri görselleştirilmiştir.

## 6. Sonuç

Bu raporda, staj süresi boyunca edinilen bilgi ve deneyimler sistematik olarak incelenmiş ve karşılaştırmalı bir bakış açısıyla sunulmuştur. PostgreSQL üzerinde gerçekleştirilen uygulamalar sayesinde hem teorik hem de pratik anlamda deneyim kazanılmıştır. Oracle ve MySQL ile yapılan çalışmalar aracılığıyla farklı veritabanı yönetim sistemlerinin güçlü ve zayıf yönleri gözlemlenmiştir. Elde edilen sonuçlar, veritabanı yönetim sistemleri seçimi yapılırken ihtiyaçlara göre doğru teknolojinin belirlenmesinde yol gösterici olacaktır.
