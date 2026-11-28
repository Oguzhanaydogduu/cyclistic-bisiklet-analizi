# Cyclistic: 5,4 Milyon Sürüşte Üyeler ve Gündelik Kullanıcılar

Chicago'nun bisiklet paylaşım sistemi Divvy'nin 2025 yılına ait 12 aylık sürüş verisini (5,55 milyon satır) SQL Server'da birleştirdim, temizledim ve özetledim. Sonuçları Power BI ile görselleştirip yönetim ekibine sunulacak bir karar sunumuna dönüştürdüm.

Sunumun PDF hâli [burada](sunum/Cyclistic_Uye_ve_Gundelik_Kullanici_Analizi.pdf), SQL betikleri [`sql/`](sql/) klasöründe.

## Sorulan soru

Cyclistic, Chicago'da 5.800'den fazla bisiklet ve 600'ü aşkın istasyonla çalışan kurgusal bir bisiklet paylaşım şirketi. Gerçek veri olarak Divvy'nin verisi kullanılıyor. Finans ekibine göre yıllık üyeler gündelik kullanıcılardan çok daha kârlı. Pazarlama direktörü de büyümenin yolunu yeni müşteri bulmakta değil, sistemi zaten kullanan gündelik kullanıcıları yıllık üyeye dönüştürmekte görüyor.

Bana sorulan soru şuydu: yıllık üyeler ile gündelik kullanıcılar bisikletleri nasıl farklı kullanıyor?

Bu soruyu pazarlama direktörü, pazarlama analitiği ekibi ve önerileri onaylayacak yönetim ekibi için cevapladım. Proje, Google Data Analytics sertifika programındaki Cyclistic vaka çalışmasına dayanıyor ve programın Sor, Hazırla, İşle, Analiz Et, Paylaş, Harekete Geç adımlarını izliyor.

## Kısaca ne buldum?

Üyeler bisikleti çoğunlukla işe gidip gelmek için, kısa ve düzenli sürüşlerde kullanıyor. Gündelik kullanıcılar ise hafta sonları, yaz aylarında ve sahil boyunca daha uzun, keyif amaçlı sürüşler yapıyor.

| | Gündelik kullanıcı | Yıllık üye |
|---|---|---|
| Sürüş payı | %35,5 (1,92 milyon) | %64,5 (3,48 milyon) |
| Medyan sürüş süresi | 11,9 dk | 8,7 dk |
| 30 dakikayı aşan sürüşler | %15,6 | %5,5 |
| Hafta sonu payı | %37 | %23 |
| Yaz aylarının payı | %47,5 | %36,0 |
| Başladığı istasyona dönen sürüşler | %8,2 | %2,2 |

## Veri

Divvy'nin kamuya açık sürüş verisini kullandım. Veri Motivate International Inc. tarafından yayımlanıyor. Ocak-Aralık 2025 dönemini kapsayan 12 aylık CSV dosyası toplamda yaklaşık 1 GB ve 5.552.994 sürüş içeriyor. Her satırda sürüş kimliği, bisiklet tipi, başlangıç ve bitiş zamanı, başlangıç ve bitiş istasyonu ile koordinatları ve kullanıcı tipi var.

Veride kişisel bilgi yok. Kullanıcı kimliği de bulunmadığı için aynı kişinin tekrar eden sürüşleri takip edilemiyor.

Ham CSV dosyalarını depoya koymadım, çünkü lisans verinin ayrı bir veri seti olarak yeniden yayımlanmasına izin vermiyor. Veriyi Divvy Veri Lisans Sözleşmesi kapsamında analiz amacıyla kullandım. Bu projenin Divvy, Lyft ya da Motivate ile bir bağlantısı yok. Cyclistic, vaka çalışmasındaki kurgusal şirket.

## Nasıl çalıştım?

Çalışmayı beş SQL betiğine böldüm:

1. [`01_veri_birlestirme.sql`](sql/01_veri_birlestirme.sql): 12 aylık tabloyu dinamik SQL ile sabit tipli tek bir tabloda birleştiriyor ve her ayın satır sayısını doğruluyor.
2. [`02_hesaplanan_sutunlar.sql`](sql/02_hesaplanan_sutunlar.sql): sürüş süresi, haftanın günü, saat, ay ve mevsim sütunlarını ekliyor.
3. [`03_veri_temizligi.sql`](sql/03_veri_temizligi.sql): yedi temizlik kuralını uyguluyor ve her kuralın kaç satır sildiğini `cleaning_log` tablosuna yazıyor.
4. [`04_ozet_tablolar.sql`](sql/04_ozet_tablolar.sql): gün, saat, ay, süre aralığı, bisiklet tipi, istasyon ve gidiş-dönüş için üye ve gündelik kullanıcı özetlerini üretiyor.
5. [`05_powerbi_temizlik_tablosu.sql`](sql/05_powerbi_temizlik_tablosu.sql): Power BI'daki temizlik tablosunu besleyen sorgu.

Özet tabloları Power BI'a bağlayıp grafikleri orada hazırladım, sonra bulguları ve önerileri yönetim sunumunda topladım.

Kullandığım teknikler arasında dinamik SQL (`sp_executesql`), `TRY_CONVERT` ile güvenli tip dönüşümü, pencere fonksiyonları (`ROW_NUMBER`, `SUM() OVER`, `PERCENTILE_CONT`), CTE ile tekrar eden kayıt silme, `@@ROWCOUNT` ile temizlik kaydı tutma ve harmanlama (collation) farklarına dayanıklı metin eşleştirme var.

## Veri temizliği

| Kural | Silinen | Kalan | Oran |
|---|---|---|---|
| Sürüş kimliği, başlangıç veya bitiş zamanı boş | 0 | 5.552.994 | %0,00 |
| Geçersiz kullanıcı tipi | 0 | 5.552.994 | %0,00 |
| Tekrar eden sürüş kimliği | 0 | 5.552.994 | %0,00 |
| Süre sıfır veya negatif | 29 | 5.552.965 | %0,00 |
| 1 dakikadan kısa (yanlış kilit açma, anında iade) | 146.894 | 5.406.071 | %2,65 |
| 24 saatten uzun (iade edilmemiş bisiklet) | 5.585 | 5.400.486 | %0,10 |
| Test veya bakım istasyonu | 0 | 5.400.486 | %0,00 |

Verinin %2,75'ini ayıkladım ve analizi 5.400.486 sürüş üzerinden yaptım.

İstasyon adı boş olan sürüşleri bilerek silmedim. Bunların çoğu istasyon dışına bırakılabilen elektrikli bisikletler. Silseydim elektrikli bisiklet kullanımı ve onu yoğun kullanan kullanıcılar olduğundan düşük görünecekti. Bu sürüşleri sadece istasyon analizinin dışında tuttum.

## Bulgular

Her bulgunun grafiği [sunumda](sunum/Cyclistic_Uye_ve_Gundelik_Kullanici_Analizi.pdf) var.

**Gündelik kullanıcılar daha az ama daha uzun sürüyor.** Gündelik kullanıcıların medyan sürüşü üyelerinkinden %37 daha uzun (11,9 dakikaya karşı 8,7 dakika). Ortalama yerine medyanı kullandım, çünkü birkaç saat süren uç sürüşler ortalamayı yukarı çekiyor.

**Uzun sürüşler gündelik kullanıcılarda üç kat daha sık.** Gündelik kullanıcıların sürüşlerinin %15,6'sı 30 dakikayı aşıyor, üyelerde bu oran %5,5. Üye sürüşlerinin %57'si 10 dakikanın altında.

**Gündelik kullanıcılar hafta sonu, üyeler hafta içi biniyor.** Cumartesi, gündelik kullanıcıların en yoğun günü (%20,7). Üyelerde yoğunluk salı ile perşembe arasında.

**Üyelerin sabah zirvesi işe gidip gelmeyi gösteriyor.** Üyelerde biri sabah 08:00'de, diğeri akşam 17:00'de olmak üzere iki zirve var. Gündelik kullanıcılarda sabah zirvesi yok. Akşam 17:00 zirvesi ise iki grupta da görülüyor, yani gündelik kullanıcıların bir kısmı da işten dönerken biniyor.

**Gündelik kullanımın neredeyse yarısı yazın.** Gündelik sürüşlerin %47,5'i yaz aylarında, sadece %4,1'i kışın. Üyeler yıl boyunca daha dengeli kullanıyor.

**Gündelik kullanıcılar sahilden, üyeler iş merkezlerinden yola çıkıyor.** Gündelik kullanıcıların en popüler istasyonları göl kıyısındaki ve turistik noktalardaki istasyonlar (Navy Pier, Millennium Park, Shedd Aquarium). Üyelerinkiler ise Loop ve River North'taki iş bölgelerinde.

**Gidiş-dönüş sürüşleri gündelik kullanıcılarda yaklaşık 4 kat fazla.** Gündelik sürüşlerin %8,2'si başladığı istasyonda bitiyor (üyelerde %2,2), bu da gezinti amaçlı kullanımı gösteriyor. Bisiklet tipi ise iki grubu ayırmıyor: ikisi de sürüşlerinin yaklaşık üçte ikisini elektrikli bisikletle yapıyor.

## Önerilerim

1. **Yaz ve hafta sonuna yönelik bir giriş paketi.** Yaz başında sunulan, sonra yıllık üyeliğe dönüşebilen bir hafta sonu ya da sezon paketi. Gerekçesi: gündelik sürüşlerin %47,5'i yazın, %37'si hafta sonu yapılıyor. Başarısı, paketten yıllık üyeliğe geçiş oranıyla ölçülebilir.
2. **Uzun sürüşlerde üyeliğin avantajını göstermek.** Uygulamada, sürüş bittikten sonra "üye olsaydın bu sürüş şu kadar tutardı" gibi bir mesaj. Gerekçesi: gündelik kullanıcıların medyan sürüşü %37 daha uzun ve %15,6'sı 30 dakikayı aşıyor. Başarısı, mesajı gören kullanıcıların üyeliğe geçiş oranıyla ölçülebilir.
3. **Sahil istasyonlarında ilkbahar kampanyası.** İstasyonlarda QR kod, konuma dayalı reklam ve nisan-haziran arasında sosyal medya kampanyası. Gerekçesi: gündelik kullanıcıların en sevdiği istasyonlar sahilde ve kullanım nisandan itibaren artıyor. Başarısı, istasyon bazında üyelik kayıtlarıyla ölçülebilir.

## Sınırlamalar ve sonraki adımlar

Veride kullanıcı kimliği olmadığı için aynı gündelik kullanıcının kaç kez sürdüğünü ya da şehirde yaşayıp yaşamadığını bilemiyorum. Fiyat ve gelir verisi de yok, bu yüzden üyeliğin ne kadar tasarruf ve kâr sağlayacağını hesaplayamadım. Analiz tek bir yılı (2025) kapsıyor ve hava durumunun etkisine ayrıca bakmadım. Turistik istasyonlardaki gündelik kullanıcıların bir kısmı şehir dışından gelmiş olabilir, bu kişiler üyelik için uygun hedef olmayabilir.

Sonraki adımda fiyat verisiyle üyeliğin hangi kullanım sıklığından sonra kazandırdığını hesaplamak, gündelik kullanıcılara kısa bir anketle neden üye olmadıklarını sormak, önerileri A/B testiyle denemek ve hava durumu verisini ekleyerek mevsim etkisini netleştirmek isterim.

## Depodaki dosyalar

- `sql/`: beş SQL betiği, çalıştırma sırasına göre numaralı
- `sunum/`: yönetim sunumu, PDF ve PowerPoint olarak

## Çalıştırmak isterseniz

1. Divvy'nin 2025 yılına ait 12 aylık sürüş verisini indirin (`202501` ile `202512` arası dosyalar, toplam yaklaşık 1 GB).
2. SQL Server Management Studio'da her CSV'yi *Import Flat File* ile ayrı bir tabloya aktarın (örneğin `202501-divvy-tripdata-ocak`).
3. `sql/` klasöründeki betikleri 01'den 04'e kadar sırayla çalıştırın.
4. Power BI Desktop'ta *Veri Al > SQL Server* ile `ozet_` tablolarına ve 05 numaralı sorguya bağlanın.

## English summary

How do annual members and casual riders use Cyclistic bikes differently? I combined, cleaned and summarised 5.4 million Divvy (Chicago) rides from 2025 in SQL Server (T-SQL) and visualised them in Power BI. Casual riders take 35.5% of rides but ride longer (median 11.9 vs 8.7 minutes), ride more on weekends (37% vs 23%) and in summer (47.5% vs 36%), start from lakefront and tourist stations, and return to their starting station almost four times as often. Members show a clear commuting pattern with peaks at 8 AM and 5 PM. My recommendations are a summer and weekend entry membership, an in-app "what you would have paid as a member" message after long rides, and spring campaigns at lakefront stations.

Oğuzhan Aydoğdu, Yönetim ve Bilişim Sistemleri, [GitHub](https://github.com/Oguzhanaydogduu)
