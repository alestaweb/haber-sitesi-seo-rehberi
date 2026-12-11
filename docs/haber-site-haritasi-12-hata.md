# Haber site haritası: kurulum ve 12 sık hata

Haber siteleri için ayrı bir site haritası türü var: haber site haritası. Normal site haritasından farkı, yalnızca yeni yayımlanmış haberleri ve her haber için birkaç ek bilgiyi içermesidir. Bu yazıda neyin nasıl hazırlanacağı ve yayıncıların en sık yaptığı hatalar anlatılıyor. Bilgiler Google Search Central belgesindeki (Aralık 2025 sürümü) kurallara dayanır.

## 1. Haber site haritası ne işe yarar?

Yayımladığınız haberleri Google'a hızlı bildirmenin yollarından biridir. Haberin bulunacağını ve sıralamada üst çıkacağını garanti etmez. Yalnızca keşfi kolaylaştırır. Haberin kendisi, sayfanın taranabilir olması ve içerik kalitesi yine belirleyicidir.

İki kurulum yolu var. Mevcut site haritanıza haber alanlarını ekleyebilir ya da yalnızca haberlere ayrılmış ayrı bir dosya oluşturabilirsiniz. Google ikisini de kabul ediyor. Ayrı dosyanın avantajı, Search Console'da haber URL'lerinizin durumunu ayrı izleyebilmenizdir.

## 2. Her haber için hangi bilgiler zorunlu?

- Yayın adı: haber sitenizin adı. Google Haberler'de görünen adla birebir aynı olmalı, parantez içindekiler yazılmaz.
- Yayın dili: iki veya üç harfli dil kodu. Türkçe için tr.
- Yayın tarihi: haberin sitenizde ilk yayımlandığı tarih ve saat.
- Haber başlığı: sayfadaki başlıkla aynı metin.
- Haberin adresi: tam ve doğru URL.

Her haber kaydında yalnızca bir haber bloğu, her blokta yalnızca bir yayın bloğu bulunur.

## 3. Sınırlar

- Bir dosyada en fazla 1.000 haber kaydı olabilir. Fazlası için dosyayı bölün.
- Yalnızca son iki gün içinde oluşturulan haberler listelenir.
- İki günü dolan haber ya listeden çıkarılır ya da haber bilgileri o kayıttan silinir.
- Haber olmayan günlerde dosya boş kalabilir. Google'ın belgesine göre boş dosya arama için sorun çıkarmaz. Search Console'da uyarı görebilirsiniz, bu normaldir.

## 4. Tarih biçimi

Tarih W3C biçiminde yazılır. Üç biçim kabul edilir: yalnızca gün (1997-07-16), saat ve dakikalı (1997-07-16T19:20+01:00) ve saniyeli (1997-07-16T19:20:30+01:00). Türkiye için saat dilimi farkı artı üç saattir. Saat dilimi yazmadan saat vermek sık yapılan bir yanlıştır.

## 5. 12 sık hata

**1. Her güncellemede yeni dosya üretmek.** Aynı dosya taze haberlerle güncellenir. Google belgesi, her güncellemede yeni bir site haritası oluşturulmamasını söylüyor.

**2. Eski haberleri listede bırakmak.** İki günü dolan kayıtlar listeden çıkmalıdır. Haber sistemleri bunu genellikle otomatik yapar, ama ayarın açık olduğunu kontrol edin.

**3. Yayın tarihine dosyaya eklenme zamanını yazmak.** Doğrusu haberin ilk yayımlandığı andır. Haberi sonradan düzenlediğinizde bu tarih değişmez.

**4. Saat dilimini atlamak.** Saatli yazdığınız tarihte saat dilimi bulunmazsa haber yanlış saatte görünebilir.

**5. Başlığa yazar, site adı veya tarih eklemek.** Haber başlığı alanına yalnızca haberin başlığı girilir. Google başlığı kendi ekranında kısaltabilir, bu yüzden sayfadaki başlıkla aynı olması önemlidir.

**6. Yayın adını yanlış yazmak.** Google Haberler'de görünen adla harfi harfine aynı olmalıdır. Site başlığındaki sloganı veya ek metni almayın.

**7. Dil kodunu yanlış yazmak.** Türkçe sitelerde tr kullanılır. Dosya boyunca tek bir biçimde kalın.

**8. 1.000 kaydı aşmak.** Yoğun yayın yapan siteler sınırı aşabilir. Dosyayı bölün ve bir indeks dosyasından bağlayın.

**9. Taramaya kapalı adresleri listelemek.** robots.txt ile engellenen sayfanın haber kaydı işe yaramaz. Haber sayfalarının taramaya açık olduğunu Search Console'daki URL Denetimi ile doğrulayın.

**10. Yönlendirilen veya kanonik adresi farklı olan URL'leri yazmak.** Listede haberin son ve kanonik adresi bulunmalıdır. Yönlendirme zinciri üzerinden verilen adresler keşfi geciktirir.

**11. Haber olmayan sayfaları eklemek.** Kategori sayfası, etiket sayfası, ilan ve reklam sayfaları haber site haritasına girmez.

**12. Dosyayı Search Console'a bildirmemek.** Dosyanın adresini Search Console'daki Site Haritaları bölümünden gönderin. robots.txt içine site haritası adresini yazmak da Google'ın dosyayı bulmasını kolaylaştırır.

## 6. Kurulumdan sonra nasıl denetlenir?

1. Dosya adresini tarayıcıda açın. Haberler yeni mi, eski haber kalmış mı bakın.
2. Rastgele üç haber seçip başlıklarını sayfadaki başlıkla karşılaştırın.
3. Search Console'da Site Haritaları raporunda durumun başarılı olduğunu ve keşfedilen URL sayısının beklediğiniz kadar olduğunu görün.
4. Bir hafta sonra dizine eklenen haber sayısına bakın. Büyük fark varsa taranabilirliği ve içerik kalitesini inceleyin.
5. Yeni bir haber yayımlayıp birkaç dakika içinde dosyada görünüp görünmediğini deneyin.

## 7. Kontrol listesi

- Haber site haritası ya mevcut haritaya eklendi ya da ayrı dosya olarak hazırlandı.
- Her kayıtta yayın adı, dil, tarih ve başlık var.
- Yayın adı Google Haberler'deki adla aynı.
- Tarihler W3C biçiminde ve saat dilimi belirtilmiş.
- İki günden eski haberler listeden çıkıyor.
- Bir dosyada 1.000 kayıt aşılmıyor.
- Yalnızca haber sayfaları listeleniyor.
- Adresler kanonik ve taranabilir.
- Dosya Search Console'a gönderildi.
- Haftada bir Site Haritaları raporu kontrol ediliyor.

## Resmî kaynaklar

- Google Search Central, Haber site haritaları: https://developers.google.com/search/docs/crawling-indexing/sitemaps/news-sitemap
- Google Search Central, Site haritası genel bilgisi: https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview
- Sitemaps protokolü: https://www.sitemaps.org/

Bu yazı eğitim amaçlıdır. Google belgeleri zamanla değişebilir; uygulamadan önce güncel sayfaya bakın.

Hazırlayan: AlestaSoft
