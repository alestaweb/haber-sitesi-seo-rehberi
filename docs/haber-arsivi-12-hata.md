# Haber arşivi: eski haberleri güncellemek, birleştirmek ve kaldırmak için 12 sık hata

Birkaç yıl yayın yapan her haber sitesinde binlerce eski sayfa birikir. Bir kısmı hâlâ okunur, bir kısmı güncelliğini yitirmiştir, bazıları da düzeltilmesi ya da kaldırılması gereken bilgiler taşır. Arşivi "temizlemek" için topluca silmek de hiç dokunmamak da sorun çıkarır. Bu yazı, editörler ve site yöneticileri için en sık yapılan 12 hatayı ve doğrusunu anlatır.

## Başlamadan önce: dört seçenek

Her eski haber için karar aslında dört seçenekten biridir:

- **Olduğu gibi bırakmak:** bilgi doğru, sayfa zararsız.
- **Güncellemek:** konu sürüyor ya da sayfa hâlâ okunuyor.
- **Birleştirmek:** aynı olayı anlatan birkaç zayıf sayfa var.
- **Kaldırmak:** yayında kalması için neden yok ya da kalmaması gerekiyor.

## Karar verirken yapılan hatalar

### 1. Yalnız yaşa bakarak silmek

"İki yıldan eski her şey gitsin" kuralı, hâlâ aranan açıklayıcı haberleri, biyografileri ve yerel olay kayıtlarını da götürür. Doğrusu: silmeden önce sayfanın son 12 aydaki arama tıklamalarına, aldığı dış bağlantılara ve haber değeri taşıyıp taşımadığına bakın.

### 2. Liste çıkarmadan toplu işlem yapmak

Hangi adresin neden silindiği bilinmezse hata geri alınamaz. Doğrusu: adres, başlık, karar, yeni hedef ve tarih sütunları olan bir tablo tutun. İşlemden önce veritabanı ve dosya yedeği alın, küçük bir grupla deneyin.

### 3. Tek editörün sessizce silmesi

Haberin kaldırılması yayın kararıdır. Kimin isteyebileceği, kimin onaylayacağı ve kaydın nerede tutulacağı yazılı olsun. Mahkeme kararı, yayından kaldırma talebi veya düzeltme ve cevap yazısı geldiğinde süreler kısa olabilir; beklemeden hukuk danışmanınıza iletin.

## Güncellerken yapılan hatalar

### 4. İçeriği değiştirmeden tarihi yenilemek

Eski haberi bugün yayımlanmış gibi göstermek okuru yanıltır. Doğrusu: ilk yayın tarihini koruyun. Anlamlı bir değişiklik yaptıysanız ayrıca "Güncellendi" tarihi ekleyin; sayfada görünen tarihle yapılandırılmış verideki tarih birbirini tutsun.

### 5. Neyin değiştiğini yazmamak

Sessizce değiştirilen bir rakam ya da isim, ekran görüntüsüyle karşınıza çıkar. Doğrusu: önemli düzeltmeyi haberin içinde kısa bir notla belirtin: neyin, ne zaman, neden değiştiği.

### 6. Devam eden olayda her gelişmeye kopuk sayfa açmak

Aynı olayın beş ayrı sayfası birbirine bağlanmazsa okur en eskisine düşüp güncel durumu göremez. Doğrusu: ana bir sayfa belirleyin, eski haberlerin başına "Son durum" bağlantısı koyun.

## Birleştirirken ve kaldırırken yapılan hatalar

### 7. Her silinen sayfayı ana sayfaya yönlendirmek

Okur aradığını bulamaz; arama motorları da alakasız yönlendirmeyi "bulunamadı" sayfası gibi değerlendirebilir. Doğrusu: gerçek bir karşılığı varsa o sayfaya kalıcı (301) yönlendirme yapın; yoksa 404 ya da 410 döndürün.

### 8. "Bulunamadı" sayfasını başarılı yanıtla vermek

Ekranda "haber kaldırıldı" yazarken sunucu 200 yanıtı veriyorsa sayfa hâlâ var sayılır. Doğrusu: yanıt kodunu kontrol edin. Google, 404 ve 410 gibi 4xx yanıtlarını (429 hariç) içeriğin var olmadığı biçiminde değerlendirir.

### 9. noindex ile robots.txt'yi birlikte kullanmak

Sayfayı arama sonuçlarından çıkarmak için noindex eklediyseniz aynı adresi robots.txt ile engellemeyin. Tarayıcı sayfaya giremezse noindex talimatını göremez.

### 10. Geçici kaldırma aracını kalıcı sanmak

Search Console'daki Kaldırmalar aracı adresi arama sonuçlarından yaklaşık altı ay gizler; sayfayı silmez. Kalıcı sonuç için sayfayı kaldırın, şifreyle koruyun ya da noindex ekleyin.

### 11. İç bağlantıları ve site haritasını unutmak

Kaldırılan habere kategori sayfasından, "ilgili haberler" kutusundan ve site haritasından bağlantı kalırsa okur boş sayfaya gider. Doğrusu: işlemden sonra iç bağlantıları yeni hedefe çevirin ve kaldırılan adresleri site haritasından çıkarın. Haberle birlikte görselini de ayrıca kontrol edin; dosya kendi adresinde açılmaya devam edebilir.

### 12. İşlemden sonra hiç bakmamak

Yönlendirme zinciri, yanlış hedef ya da yanlışlıkla silinen bir sayfa ancak kontrol edilince görülür. Doğrusu: hemen ardından örnek adresleri tek tek açın; sonraki haftalarda Search Console'da "Bulunamadı" kayıtlarını ve trafiği izleyin.

## Üç aylık arşiv turu

1. En çok okunan eski haberleri listeleyin; bilgisi eskiyen var mı?
2. Süren olaylarda ana sayfa güncel mi, eski haberler ona bağlanıyor mu?
3. Aynı konuda birleştirilecek zayıf sayfalar var mı?
4. Kaldırma ve düzeltme taleplerinin hepsi sonuçlandı ve kaydedildi mi?
5. Kırık iç bağlantı var mı?

## Kontrol listesi

- [ ] Kaldırma ve düzeltme yetkisi yazılı.
- [ ] İşlemden önce yedek ve adres listesi hazır.
- [ ] İlk yayın tarihi korunuyor, güncelleme ayrıca gösteriliyor.
- [ ] Önemli düzeltmeler sayfada not edilmiş.
- [ ] Yönlendirmeler yalnız gerçek karşılığı olan sayfaya gidiyor.
- [ ] Kaldırılan sayfalar 404 veya 410 döndürüyor.
- [ ] noindex verilen adresler robots.txt ile engelli değil.
- [ ] İç bağlantılar ve site haritası güncel.

## Resmi kaynaklar

- HTTP yanıt kodları ve tarayıcı davranışı: https://developers.google.com/search/docs/crawling-indexing/http-network-errors
- Yönlendirmeler: https://developers.google.com/search/docs/crawling-indexing/301-redirects
- noindex kullanımı: https://developers.google.com/search/docs/crawling-indexing/block-indexing
- Sayfa tarihleri: https://developers.google.com/search/docs/appearance/publication-dates
- Kaldırmalar aracı: https://support.google.com/webmasters/answer/9689846

Hazırlayan: AlestaSoft
