# Google Discover'da görünmek: haber siteleri için 12 hata

Discover, Google uygulamasında ve telefonlardaki Google ana ekranında arama yapmadan önünüze gelen haber akışıdır. Okur bir şey yazmaz; Google, kişinin ilgi alanına göre yazı önerir. Birçok haber sitesinde Discover trafiği bazı günler aramadan gelen trafiği geçer, ertesi gün neredeyse sıfıra iner.

Bu yazı, Discover'a girmek için "özel bir ayar" arayan editörler ve site sahipleri için hazırlandı. Kısa cevap şu: özel bir etiket yok. Google'ın kendi belgesine göre sayfa dizine eklenmişse ve Discover içerik politikalarına uyuyorsa Discover'da gösterilmeye uygundur. Uygun olmak gösterileceği anlamına gelmez. Aşağıdaki hatalar ise uygun olan bir haberin şansını düşürür.

## Önce üç temel bilgi

1. **Yapılandırılmış veri ya da başvuru gerekmez.** Discover için ayrı bir kayıt formu, ücretli bir program ya da özel bir işaretleme yoktur.
2. **Görsel belirleyicidir.** Discover kart şeklinde bir akıştır; büyük ve kaliteli görsel, kartın dikkat çekip çekmeyeceğini belirler.
3. **Trafik dalgalıdır.** Google, Discover trafiğinin anahtar kelime aramasından daha az öngörülebilir olduğunu ve ek bir kaynak olarak görülmesi gerektiğini açıkça yazar. Okurun ilgi alanı değişir, akışta gösterilen içerik türleri değişir, arama güncellemeleri olur. Trafik bazen yazının kalitesiyle ilgisi olmayan nedenlerle düşer.

## 12 sık hata

### 1. Görseli küçük bırakmak

Google'ın önerisi: görsel en az 1200 piksel genişlikte olmalı, toplamda 300.000 pikselden büyük olmalı ve 16:9 oranına uygun olmalı. 1280x720 boyutundaki bir görsel bu şartları karşılar. Ajanstan gelen 640 piksellik fotoğrafı olduğu gibi kullanmak, haberi küçük önizlemeli karta düşürür.

### 2. Büyük önizleme iznini vermemek

Google'a sayfanızdaki görselin büyük gösterilebileceğini söylemeniz gerekir. Bunun yolu robots meta etiketindeki max-image-preview ayarını "large" yapmaktır (AMP kullanan sitelerde bu zaten sağlanır). Bu ayar hiç yazılmazsa Google varsayılan boyutta önizleme gösterebilir. Ayar "none" ya da "standard" olarak bırakılmışsa büyük kart çıkmaz. Tema değişikliğinden sonra bu satırın kaybolması sık rastlanan bir durumdur; yazılımcınıza ya da tema ayarlarınıza bir kez sorun.

### 3. Görseli sayfada tanımlamamak

Görsel yalnız haberin gövdesinde durursa Google hangisinin ana görsel olduğunu tahmin etmek zorunda kalır. Ana görselin sayfanın paylaşım görseli (og:image) ve makale işaretlemesindeki görsel alanında da belirtilmesi gerekir. Üçünün aynı, büyük görseli göstermesi en temiz yoldur.

### 4. Logoyu ya da genel görseli kullanmak

Her haberde site logosu, "son dakika" yazılı hazır bir şablon ya da aynı kategori görseli kullanmak Google'ın kaçınılmasını istediği bir uygulamadır. Okur akışta aynı kırmızı "SON DAKİKA" görselini on kez görünce kaydırıp geçer. Haberin kendisine ait bir fotoğraf her zaman daha iyidir.

### 5. Görselin üstüne çok yazı koymak

Görselin üzerine başlığın tamamını, okları, çerçeveleri ve büyük harfli uyarıları basmak hem Google'ın önerisine aykırıdır hem de telefonda okunmaz. Başlık zaten kartın altında görünür; görselin işi olayı göstermektir.

### 6. Kırpılınca anlamını kaybeden görsel

Akış görseli farklı oranlarda kırpabilir. Kişinin yüzü ya da olayın kendisi en kenardaysa kırpılmış kartta görünmeyebilir. Görseli elle kırpıyorsanız önemli kısım ortada kalsın. Fotoğraf seçerken telefonda nasıl görüneceğini bir kez kontrol edin.

### 7. Tık tuzağı başlık

"Görenler şok oldu", "Bakın kim çıktı", "Bunu herkes merak ediyordu" gibi başlıklar Google'ın açıkça kaçınılmasını istediği türdendir. Belgeye göre başlık haberin özünü yansıtmalı; yanıltıcı, abartılı ya da merak, tahrik veya öfke uyandıran sansasyonel anlatımdan uzak durulmalı. Bu kural yalnız başlık için değil, özet metni ve görsel için de geçerlidir.

### 8. Kritik bilgiyi saklamak

"İstanbul'da bir ünlü hastaneye kaldırıldı" yazıp ismi haberin son paragrafına saklamak, okuru tıklamaya zorlama yöntemidir. Google bu tür önizlemeleri de aynı grupta sayar. Haberin kim, ne, nerede sorularına başlıkta ya da ilk cümlede cevap verin.

### 9. Discover'a uymayan içerik türünü beklemek

Google'ın belgesine göre Discover iş ilanı başvurularını, imza kampanyalarını, form sayfalarını, kod depolarını ve bağlamı verilmemiş hiciv içeriğini önermeyebilir. Ayrıca güvenli arama filtresi uygulanır; şok edici ya da beklenmedik görünen içerik filtrelenebilir. Bu tür sayfalar için Discover trafiği beklemek boşunadır.

### 10. Politika ihlali uyarısını görmemek

Discover içerik politikalarına aykırı içerik manuel işleme yol açabilir. Bu işlemler Search Console'da "Güvenlik ve Manuel İşlemler" bölümünde görünür. Discover trafiği bir anda ve uzun süre kesildiyse ilk bakılacak yer burasıdır. Uyarı yoksa sorun büyük olasılıkla politika değil, ilgi ve içerik dalgalanmasıdır.

### 11. Discover raporunu yanlış okumak

Search Console'daki Discover raporu yalnızca mülkünüz Discover'da belli bir gösterim sayısına ulaştıysa görünür. Rapor yoksa siteniz cezalı demek değildir; henüz eşiğe ulaşılmamıştır. Raporu okurken şunlara dikkat edin:

- **Gösterim:** Haber kartı ekranda göründüğünde sayılır.
- **Tıklama:** Okur karta dokunduğunda sayılır; paylaşım sayılmaz.
- **Ortalama tıklama oranı:** Tıklamanın gösterime bölünmesidir.
- Veriler kanonik adrese yazılır; kopya adresler sıfır görünür.
- En yeni gün ön veridir, sonradan değişebilir.
- Tarihler Pasifik saatine göredir; gün sınırı Türkiye saatiyle aynı değildir.
- Tablo en fazla 1.000 satır gösterir; toplamlar bu yüzden grafikten farklı olabilir.

### 12. Tek bir günün düşüşünden hüküm çıkarmak

Discover trafiği düştü diye başlık yapısını, temayı ya da yayın düzenini aynı gün değiştirmek çoğu zaman yeni sorun yaratır. Önce iki üç haftalık eğilime bakın, aynı dönemde yayımladığınız haber türlerini karşılaştırın, manuel işlem olup olmadığını kontrol edin. Discover'ı ana trafik kaynağı değil, iyi haberin ödülü gibi düşünmek daha sağlıklıdır.

## Editör için yayın öncesi kontrol listesi

- [ ] Haberin ana görseli en az 1200 piksel genişlikte ve 16:9 oranına uygun.
- [ ] Görsel haberin kendisine ait; logo, hazır şablon ya da kategori görseli değil.
- [ ] Görselin üzerinde başlık, ok, büyük yazı yok.
- [ ] Görselin önemli kısmı ortada; telefonda kırpılınca da anlaşılıyor.
- [ ] Ana görsel paylaşım görseli ve makale işaretlemesinde de tanımlı.
- [ ] Sitenin robots meta ayarında büyük görsel önizlemesine izin verilmiş (max-image-preview: large).
- [ ] Başlık haberin özünü söylüyor; merak tuzağı, abartı, öfke dili yok.
- [ ] Kim, ne, nerede bilgisi başlıkta ya da ilk cümlede.
- [ ] Özet metni başlığı tekrar etmiyor ve yanıltmıyor.
- [ ] Search Console'da "Güvenlik ve Manuel İşlemler" bölümü ayda bir kontrol ediliyor.
- [ ] Discover raporu haftalık eğilimle okunuyor, tek günlük düşüşe göre karar verilmiyor.

## Resmî kaynaklar

- Google Arama Merkezi — Google Discover ve web siteniz: https://developers.google.com/search/docs/appearance/google-discover
- Search Console Yardım — Discover performans raporu: https://support.google.com/webmasters/answer/9216516
- Google Arama Merkezi — Robots meta etiketi ve max-image-preview: https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag

---

Bu yazı eğitim amaçlıdır. Arama motoru kuralları değişebilir; uygulamadan önce güncel belgeleri kontrol edin.

Hazırlayan: Alesta WEB — İzmir
