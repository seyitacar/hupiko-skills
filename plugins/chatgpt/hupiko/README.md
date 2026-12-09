# Hupiko

Trendyol, Hepsiburada ve WooCommerce mağazanızı Hupiko üzerinden yapay zeka asistanınıza bağlar. Eklenti iki parçadan oluşur: Hupiko bağlantısı (MCP sunucusu) ve bu bağlantının araçlarını hazır iş akışlarına çeviren beceriler. Satış raporu, stok uyarısı, kâr, iade, hakediş ve sipariş sorularınızı sohbetten sorarsınız.

## Kullanım

1. Eklentiyi kurun. Claude Code'da tek adım: `/plugin install hupiko --marketplace seyitacar/hupiko-skills`. claude.ai ve diğer uygulamalar için kurulum adımları beceri deposunun README dosyasında: https://github.com/seyitacar/hupiko-skills
2. Eklenti sayfasındaki Hupiko bağlantısını ekleyin ve Hupiko hesabınızla giriş yapıp izin verin.
3. Sorunuzu kendi cümlenizle yazın; uygun beceri otomatik devreye girer.

Örnek sorular:

- "Bugün ne yapmalıyım?"
- "Geçen haftanın satış raporunu çıkar."
- "Hangi ürünlerin stoğu bitiyor?"
- "Zarar ettiğim ürünler hangileri?"
- "Bu hafta ne kadar ödeme alacağım?"

## Beceriler

| Beceri | Ne yapar |
|---|---|
| `hupiko-asistan` | Soruyu doğru beceriye yönlendirir, genel durum özeti verir |
| `gunluk-acilis-turu` | Yapılacaklar, gönderilecek siparişler, müşteri soruları, tükenen ürünler, dünün cirosu |
| `haftalik-satis-raporu` | Haftalık ciro, platformlar, çok satanlar, iadeler |
| `aylik-kapanis-raporu` | Aylık ciro, kârı en düşük ürünler, hakediş durumu |
| `stok-uyari-turu` | Tükenen ve azalan ürünler, çok satanlarla kesişim |
| `kar-dusen-urunler` | En az kâr eden ya da zarar eden ürünler |
| `iade-analizi` | İade oranı en yüksek ürünler, 30 ve 90 gün karşılaştırması |
| `platform-karsilastirmasi` | Trendyol, Hepsiburada ve WooCommerce yan yana |
| `hakedis-takvimi` | Sıradaki ödemeler, geciken ödeme, son 30 günde ödenen |
| `siparis-sorgulama` | Sipariş numarası, takip numarası ya da alıcı adıyla sipariş durumu |
| `yukselen-dusen-urunler` | Satışı en çok artan ve azalan ürünler |
| `urun-bilgisi-duzenleme` | Tek ürünün adını, açıklamasını ya da özelliklerini değiştirir (bağlantıda "Değişiklik yapsın" izniyle) |
| `kategori-marka-esleme` | Eşlenmemiş kategori ve markalar, platformdaki adaylar, onayınızla eşleme |
| `yeni-urun-ekleme` | Hupiko'da yeni ürün (gerekirse renk / beden üyeleriyle) oluşturur; platforma göndermez (bağlantıda "Değişiklik yapsın" izniyle) |
| `platformda-listeleme` | Ürün bir platformda listelenmeye hazır mı, eksiği ne; onayınızla Trendyol, Hepsiburada ya da WooCommerce'te listeleme için gönderir (gönderim bağlantıda "Değişiklik yapsın" izniyle) |

`urun-bilgisi-duzenleme`, `kategori-marka-esleme`, `yeni-urun-ekleme` ve `platformda-listeleme` dışındaki beceriler yalnız okur; fiyat, stok ya da sipariş değiştirmez. Ürün bilgisi değişikliği yalnız bağlantıyı kurarken "Değişiklik yapsın" izni verdiyseniz yapılır ve Hupiko İşlem Günlüğü'nde görünür; diğer değişiklikleri Hupiko panelinden yaparsınız.
İstisna: `kategori-marka-esleme` becerisi, bağlantıda "Değişiklik yapsın" izni varsa sohbette onayladığınız kategori ya da marka eşlemesini kaydeder; var olan eşlemeyi değiştirmez, kaldırmaz.
İstisna: `yeni-urun-ekleme` becerisi, bağlantıda "Değişiklik yapsın" izni varsa sohbette onayladığınız tek ürünü Hupiko'da oluşturur; ürün hiçbir platforma gönderilmez, var olan ürünler değişmez.
İstisna: `platformda-listeleme` becerisi, bağlantıda "Değişiklik yapsın" izni varsa sohbette onayladığınız tek ürünü tek platformda listeleme için gönderir (panelin Platformda Listele butonuyla aynı kurallar); gönderim Hupiko'da İşlem Günlüğü'nde görünür.
İstisna: siz açıkça isterseniz `hupiko-asistan` Platform Tutarsızlıkları'ndaki bir satırı paneldeki aksiyonla giderir (Hupiko değerini gönder, platformdakini al, platforma özel bırak, yeniden gönder, yoksay, mevcut listelemeyle eşleştir, listelenmesin, platforma gönderme). Bunun için bağlantıda "Değişiklik yapsın" izni gerekir ve her değişiklik Hupiko'da İşlem Günlüğü'nde görünür.

## Veri

Beceriler kendi başına veri göndermez ve saklamaz. Asistan, sizin izin verdiğiniz Hupiko bağlantısı üzerinden yalnız Hupiko hesabınızda görme yetkiniz olan özet verileri okur: satış ve ciro toplamları, ürün adı ve stok kodu, stok, iade ve kâr sayıları, hakediş tutarları, sipariş durumu ve alıcı adı. Alıcının telefonu, adresi, e-postası ve kimlik numarası, müşteri sorusu ve yorum metinleri gönderilmez. Bağlantıyı istediğiniz an Hupiko'da Ayarlar > Yapay Zeka bölümünden kaldırabilirsiniz. Ayrıntı: Hupiko Gizlilik Politikası, "Yapay zeka bağlantısı" bölümü.
