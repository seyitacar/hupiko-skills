# Hupiko Becerileri

Hupiko eklentisinin herkese açık deposu. Eklenti, Trendyol, Hepsiburada ve WooCommerce mağazanızı Hupiko üzerinden yapay zeka asistanınıza bağlar ve satış, stok, kâr, iade, hakediş ve sipariş soruları için hazır beceriler getirir. Değişiklik yapan beceriler (fiyat, stok, ürün bilgisi, yeni ürün, listeleme, eşleme) yalnız bağlantıda "Değişiklik yapsın" izni verdiyseniz ve sizin onayınızla çalışır; sipariş değiştirilmez.

Eklentiyi kullanmak için bir Hupiko hesabı gerekir.

## Claude'da kurulum

claude.ai ya da Claude masaüstü uygulamasında:

1. **Customize > Plugins** sayfasını açın (https://claude.ai/customize/plugins).
2. **Add > Add marketplace** seçin ve `seyitacar/hupiko-skills` yazın.
3. Listede Hupiko eklentisini açıp **Add** seçin.
4. Eklentinin **Connectors** bölümünde Hupiko bağlantısını bağlayın, Hupiko hesabınızla giriş yapıp izin verin.

Claude Code'da:

```
/plugin marketplace add seyitacar/hupiko-skills
/plugin install hupiko@hupiko-skills
```

Kabuktan tek komutla: `claude plugin install hupiko --marketplace seyitacar/hupiko-skills`

## ChatGPT'de kurulum

ChatGPT eklenti dizini başvurusu hazırlanıyor; eklenti dizinde yayınlanınca kurulum adımları buraya eklenir. ChatGPT paketi `plugins/chatgpt/hupiko` klasöründedir. Codex kullanıyorsanız depoyu pazar olarak ekleyebilirsiniz:

```
codex plugin marketplace add seyitacar/hupiko-skills
```

## Bağlantı adresi

Eklenti Hupiko bağlantısını (MCP sunucusu) kendisi tanımlar: `https://app.hupiko.com/mcp`. Bağlantıyı istediğiniz an Hupiko'da Ayarlar > Yapay Zeka bölümünden kaldırabilirsiniz.

## Destek ve gizlilik

- Yardım merkezi: https://hupiko.com/yardim/
- İletişim: https://hupiko.com/iletisim/
- Gizlilik Politikası: https://hupiko.com/yasal/gizlilik/
- Kullanım Koşulları: https://hupiko.com/yasal/kullanim/

## Depo yapısı

- `.claude-plugin/marketplace.json`: Claude eklenti pazarı
- `.agents/plugins/marketplace.json`: ChatGPT ve Codex eklenti pazarı
- `plugins/claude/hupiko`: Claude eklentisi
- `plugins/chatgpt/hupiko`: ChatGPT eklentisi

Bu depodaki dosyalar Hupiko panelinin kaynağından otomatik üretilir; değişiklik önerileri için iletişim sayfasını kullanın.

## Lisans

MIT. Ayrıntı: `LICENSE`.

## Eklenti hakkında

Trendyol, Hepsiburada, WooCommerce ve Shopify mağazanızı Hupiko üzerinden yapay zeka asistanınıza bağlar. Eklenti iki parçadan oluşur: Hupiko bağlantısı (MCP sunucusu) ve bu bağlantının araçlarını hazır iş akışlarına çeviren beceriler. Satış raporu, stok uyarısı, kâr ve gider, iade, müşteri, hakediş ve sipariş sorularınızı sohbetten sorarsınız.

### Kullanım

1. Eklentiyi kurun. Claude Code'da tek adım: `/plugin install hupiko --marketplace seyitacar/hupiko-skills`. claude.ai ve diğer uygulamalar için kurulum adımları beceri deposunun README dosyasında: https://github.com/seyitacar/hupiko-skills
2. Eklenti sayfasındaki Hupiko bağlantısını ekleyin ve Hupiko hesabınızla giriş yapıp izin verin.
3. Sorunuzu kendi cümlenizle yazın; uygun beceri otomatik devreye girer.

Örnek sorular:

- "Bugün ne yapmalıyım?"
- "Geçen haftanın satış raporunu çıkar."
- "Hangi ürünlerin stoğu bitiyor?"
- "Zarar ettiğim ürünler hangileri?"
- "Bu ay net kârım ne kadar, hangi platform daha kârlı?"
- "Mavi Kupa'nın iade oranı kaç, neden iade ediliyor?"
- "AB-1024 kodlu ürüne 20 adet geldi, stoğa işle."
- "Bu hafta ne kadar ödeme alacağım?"

### Beceriler

| Beceri | Ne yapar |
|---|---|
| `hupiko-asistan` | Soruyu doğru beceriye yönlendirir, genel durum özeti verir |
| `gunluk-acilis-turu` | Yapılacaklar, gönderilecek siparişler, müşteri soruları, tükenen ürünler, dünün cirosu |
| `haftalik-satis-raporu` | Haftalık ciro, platformlar, çok satanlar, iadeler |
| `aylik-kapanis-raporu` | Aylık ciro, net kâr ve giderler, son 12 ay, kârı en düşük ürünler, hakediş durumu |
| `stok-uyari-turu` | Tükenen ve azalan ürünler, çok satanlarla kesişim; onayınızla tek ürünün stoğunu değiştirir (stok girişi, sayım farkı; bağlantıda "Değişiklik yapsın" izniyle) |
| `kar-dusen-urunler` | En az kâr eden ya da zarar eden ürünler; onayınızla tek ürünün fiyatını ya da indirimli fiyatını değiştirir (bağlantıda "Değişiklik yapsın" izniyle) |
| `iade-analizi` | İade oranı ve nedenleri, platform başına iade oranı, iade oranı en yüksek ürünler, 30 ve 90 gün karşılaştırması |
| `platform-karsilastirmasi` | Trendyol, Hepsiburada, WooCommerce ve Shopify yan yana: ciro, net kâr, kesintiler, iade oranı |
| `hakedis-takvimi` | Sıradaki ödemeler, geciken ödeme, son 30 günde ödenen |
| `siparis-sorgulama` | Sipariş numarası, takip numarası ya da alıcı adıyla sipariş durumu |
| `yukselen-dusen-urunler` | Satışı en çok artan, azalan ve yeni satmaya başlayan ürünler |
| `urun-bilgisi-duzenleme` | Tek ürünün adını, açıklamasını ya da özelliklerini değiştirir; çok ürüne aynı değişikliği (fiyat, stok, marka, KDV, ad...) önizlemeyle gösterip onayınızla Toplu Düzenle olarak yapar (bağlantıda "Değişiklik yapsın" izniyle) |
| `kategori-marka-esleme` | Eşlenmemiş kategori ve markalar, platformdaki adaylar, onayınızla eşleme |
| `yeni-urun-ekleme` | Hupiko'da yeni ürün (gerekirse renk / beden üyeleriyle) oluşturur; platforma göndermez (bağlantıda "Değişiklik yapsın" izniyle) |
| `platformda-listeleme` | Ürün bir platformda listelenmeye hazır mı, eksiği ne; onayınızla Trendyol, Hepsiburada, WooCommerce ya da Shopify'da listeleme için gönderir, çok ürünü toplu kontrol edip hazır olanları birlikte gönderir (gönderim bağlantıda "Değişiklik yapsın" izniyle) |

`urun-bilgisi-duzenleme`, `kategori-marka-esleme`, `yeni-urun-ekleme`, `platformda-listeleme`, `kar-dusen-urunler` (fiyat güncelleme) ve `stok-uyari-turu` (stok girişi) dışındaki beceriler yalnız okur; sipariş hiçbir beceriyle değişmez. Ürün bilgisi değişikliği yalnız bağlantıyı kurarken "Değişiklik yapsın" izni verdiyseniz yapılır ve Hupiko İşlem Günlüğü'nde görünür; diğer değişiklikleri Hupiko panelinden yaparsınız.
İstisna: `kar-dusen-urunler` ve `stok-uyari-turu` becerileri, bağlantıda "Değişiklik yapsın" izni varsa tek ürünün fiyatını, indirimli fiyatını ya da stoğunu değiştirir: önce şu anki değeri gösterir, siz onaylamadan uygulamaz. Fiyat emniyeti uyarısı (0 ₺, maliyetin altı, mevcut fiyattan çok farklı) olan fiyat uygulanmaz, değişikliği Hupiko panelinden onaylarsınız. Değişiklik Fiyat Gönder / Stok Gönder açık platformlara gider ve İşlem Günlüğü'nde görünür.
İstisna: `kategori-marka-esleme` becerisi, bağlantıda "Değişiklik yapsın" izni varsa sohbette onayladığınız kategori ya da marka eşlemesini kaydeder; var olan eşlemeyi değiştirmez, kaldırmaz.
İstisna: `yeni-urun-ekleme` becerisi, bağlantıda "Değişiklik yapsın" izni varsa sohbette onayladığınız tek ürünü Hupiko'da oluşturur; ürün hiçbir platforma gönderilmez, var olan ürünler değişmez.
İstisna: `platformda-listeleme` becerisi, bağlantıda "Değişiklik yapsın" izni varsa sohbette onayladığınız ürünü platformda listeleme için gönderir (panelin Platformda Listele butonuyla aynı kurallar); gönderim Hupiko'da İşlem Günlüğü'nde görünür.

Toplu işlem: çok ürüne aynı değişiklik ya da çok ürünü birlikte listeleme önce önizlenir (kaç ürün değişecek, örnekler, uyarılar); siz onaylarsanız panelin Toplu Düzenle ve toplu Platformda Listele işiyle aynı kurallarla yapılır. Fiyat uyarısı olan ürünler sohbetten uygulanmaz; toplu düzenleme İşlem Günlüğü'nden 72 saat içinde geri alınabilir.
İstisna: siz açıkça isterseniz `hupiko-asistan` Platform Tutarsızlıkları'ndaki bir satırı paneldeki aksiyonla giderir (Hupiko değerini gönder, platformdakini al, platforma özel bırak, yeniden gönder, yoksay, mevcut listelemeyle eşleştir, listelenmesin, platforma gönderme). Bunun için bağlantıda "Değişiklik yapsın" izni gerekir ve her değişiklik Hupiko'da İşlem Günlüğü'nde görünür.

### Veri

Beceriler kendi başına veri göndermez ve saklamaz. Asistan, sizin izin verdiğiniz Hupiko bağlantısı üzerinden yalnız Hupiko hesabınızda görme yetkiniz olan özet verileri okur: satış ve ciro toplamları, ürün adı ve stok kodu, stok, iade, kâr ve gider sayıları, hakediş tutarları, sipariş durumu, alıcı adı ve müşteri başına sipariş sayıları. Kâr verisini görme yetkisi olmayan üye kâr, ciro ve gider verisini görmez. Alıcının telefonu, adresi, e-postası ve kimlik numarası, müşteri sorusu ve yorum metinleri gönderilmez. Bağlantıyı istediğiniz an Hupiko'da Ayarlar > Yapay Zeka bölümünden kaldırabilirsiniz. Ayrıntı: Hupiko Gizlilik Politikası, "Yapay zeka bağlantısı" bölümü.
