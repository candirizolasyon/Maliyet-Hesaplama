# Candır İzolasyon — Maliyet Hesaplama

Candır İzolasyon için tek sayfalık, Türkçe yalıtım maliyeti tahmin ve proforma taslağı uygulaması. Harici kütüphane veya sunucu gerektirmez; `index.html` dosyasını açarak çalıştırabilir ya da GitHub Pages ile yayınlayabilirsiniz.

## Özellikler

- Yalıtım alanı, uygulama türü, bölge, müşteri/proje ve fire oranı girişi.
- Bölgeye özel malzeme tüketimi (birim/m²), malzeme fiyatı ve saatlik işçilik.
- İşçilik saat/m², genel gider, kâr ve KDV varsayımlarını düzenleyebilen yönetim paneli.
- Maliyet kırılımı, malzeme metrajı, indirim hesabı ve yazdırılabilir/PDF olarak kaydedilebilir proforma taslağı.
- Yönetim ayarlarını JSON olarak dışa/içe aktarma.
- Mobil uyumlu arayüz; varsayılan örnek profiller yedi coğrafi bölgeyi kapsar.

## Kullanım

1. `index.html` dosyasını tarayıcıda açın veya GitHub Pages'i `main` dalı ve kök dizin üzerinden etkinleştirin.
2. **Yönetim** bölümünde her bölgenin fiyat ve tüketim varsayımlarını firmanızın güncel rakamlarıyla değiştirin ve **Ayarları kaydet**'e basın.
3. Proje alanlarını doldurup **Maliyeti hesapla**'yı seçin.
4. **Proforma taslağını yazdır / PDF kaydet** ile tarayıcınızdan çıktı alın.

### Hesaplama yaklaşımı

- Malzeme metrajı = alan × (1 + fire oranı) × bölge profilindeki birim/m² tüketim.
- Malzeme tutarı = metraj × birim fiyat.
- İşçilik = alan × saat/m² × bölge saatlik işçilik bedeli.
- Genel gider ve kâr, ara toplama uygulanır; indirim vergi öncesinde düşülür; KDV son aşamada hesaplanır.

Bunlar yalnızca tahmini başlangıç değerleridir; varsayılan fiyatlar örnek amaçlıdır ve piyasa teklifi olarak kullanılmamalıdır. Vergi oranını ve hesap yöntemini mali müşavirinizle doğrulayın. Proforma taslağı resmi fatura veya vergi belgesi değildir.

## SYL ekosistemi, sınırlar ve teşekkür

SYL'in resmi deposunda dil motoru, `.syl` programları ve SYL, sylambar, sylsir, syldamga bileşenleri belgelenmektedir. Bu depoda `maliyet_hesaplama.syl`, hesaplama yaklaşımını SYL sözdizimiyle gösterir. Proje geliştirici ve SYL fikrinin sahibi Mustafa Soylu'ya teşekkür eder.

Önemli: SYL deposundaki örnekler `MODUL_BAGLA("SYLSIR")` ve `MODUL_BAGLA("SYLDAMGA")` ifadelerinin yalnızca modül adı kancasını kaydettiğini, modül işlevlerini çalıştırmadığını açıkça belirtir. Bu başlangıç sürümü sylambar veritabanı, sylsir şifreleme veya syldamga QR/PNG üretimiyle entegre olduğunu iddia etmez. Uygulama ayarları `localStorage`'da cihaz/tarayıcı bazında saklanır.

Bu GitHub Pages sürümünde gerçek kullanıcı yönetimi, sunucu tarafı admin kimlik doğrulaması, ortak veritabanı veya erişim kontrolü yoktur. Yönetim paneli erişimi sadece demo arayüzüdür; gerçek kullanımda gizli işletme verilerini korumaz. Birden fazla kullanıcı, gerçek admin hesabı ve merkezi veri için kimlik doğrulamalı bir backend ve sunucu tarafı veritabanı gerekir. GitHub erişim token'larını hiçbir zaman HTML, `.syl` dosyası veya tarayıcı koduna koymayın.

## Proje bilgileri ve anahtar kelimeler

- **Firma:** Candır İzolasyon
- **Proje:** Yalıtım maliyet tahmini ve proforma taslağı
- **Teknoloji:** HTML, CSS, JavaScript, SYL örnek programı, offline/istemci tarafı saklama
- **Anahtar kelimeler:** yalıtım, izolasyon, maliyet hesaplama, mantolama, metraj, malzeme tüketimi, bölgesel fiyat, işçilik, proforma, Candır İzolasyon, SYL, sylambar, sylsir, syldamga, Mustafa Soylu
- **Fikir ve geliştirici kredisi:** [Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer)

> Mustafa Soylu'ya ve SYL ekosistemine katkıları için teşekkür ederiz.
