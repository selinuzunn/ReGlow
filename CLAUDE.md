# ReGlow: ortak kurallar

ReGlow, içinde ürün kalmış kozmetikleri mağazadaki bir borne ile toplar. Müşteri Eco Points kazanır. Marka ürünleri kendi teslimatlarıyla alır ve laboratuvarında boya hammaddesine çevirir.

Bu dosya her agent için geçerlidir. Bir kuralı değiştirmek gerekiyorsa önce proje sahibine sor.

## Dil
- Proje sahibi ile Türkçe konuş.
- Ekranda görünen metinler Fransızcadır.
- Müşteri metninde « déchet » (atık) deme, « fond de produit » veya « seconde vie » kullan.

## İş kuralları
- Müşteri ödeme yapmaz. Ödülleri marka seçer ve öder.
- Kalıntı yeni kozmetik olmaz, boya veya pigment olur.
- Taşımayı marka yapar, ReGlow yapmaz.
- Ürün borne kamerasıyla tanınır, barkod yedektir. Sistem emin değilse en yakın üç ürünü gösterir, müşteri seçer.
- Kalıntı (g) = tartılan ağırlık − boş ambalaj ağırlığı. Boş ağırlığı, orijinal içerik miktarını ve fotoğrafları marka kayıt sırasında verir. Boş ağırlığı olmayan ürün sisteme eklenmez.
- Bölmeler açılma şekline göredir: toz, ruj ve stick, krem ve fondöten, maskara ve gloss, boş ambalaj.

## Puan ve hile kuralları (başlangıç değerleri)
- Ürün başına 10 puan hemen verilir.
- Gram başına 1 puan, en fazla 5. Laboratuvar kontrolüne kadar beklemede kalır.
- İçerik, ürünün orijinal miktarını %5'ten fazla aşarsa teslim reddedilir.
- Aynı gün üçüncü neredeyse dolu (%80 ve üstü) üründen itibaren tüm puan beklemeye alınır.
- Puan ancak ürün bölmeye düşünce verilir.
- Yarısına kadar su doldurulmuş ürünü terazi yakalayamaz. Yakaladığını iddia etme.

## Bugünkü durum
- `index.html` tek dosyalık bir demodur: müşteri uygulaması ve borne ekranı (`#borne`). Sunucu yoktur, puanlar telefonda (localStorage) durur.
- Site GitHub Pages ile `main` dalından yayınlanır. Demo sunumda kullanılıyor, bozma.
- Kamerayla tanıma demoda simülasyondur.

## Çalışma şekli
- `main` dalına doğrudan yazma. Her iş ayrı dalda yapılır ve PR olarak gelir, proje sahibi onaylar.
- Yeni servis, ücretli araç veya hesap gerekiyorsa önce sor.
- Şifre ve gizli anahtarları repoya koyma.
- Kişisel veriyi en azda tut. Markalar yalnızca kendi verisini görür, müşteri kimliğini görmez.
- Bitirmeden önce akışı tarayıcıda dene. Neyi deneyemediğini açıkça yaz.
- Uydurma rakam kullanma. Örnek veriyi "örnek" diye işaretle.

## Sıra
1. Temel: veri tabanı, hesaplar, puan ve hile kuralları (`reglow-temel`)
2. Müşteri uygulaması ve borne (`reglow-app`)
3. Marka paneli (`reglow-marka-paneli`) ve ürün tanıma (`reglow-urun-tanima`), paralel olabilir
4. Renk formülasyonu: laboratuvar verisi gelince
