# Katkıda Bulunma

Kendi temanızı Serçe topluluğuyla paylaşmak için:

1. [`THEME_SCHEMA.md`](./THEME_SCHEMA.md)'a göre bir JSON dosyası hazırlayın (bkz. özellikle [Kontrast ve okunabilirlik rehberi](./THEME_SCHEMA.md#kontrast-ve-okunabilirlik-rehberi)). [`examples/`](./examples) klasöründeki dosyaları başlangıç noktası olarak kullanabilirsiniz.
2. Göndermeden önce [`preview/index.html`](./preview/index.html)'i tarayıcınızda açıp temanızı canlı bir mock arayüzde deneyin — hem görünümü kontrol eder hem de aynı doğrulama kurallarıyla (renk/uzunluk/yazı kalınlığı formatları) olası hataları önceden yakalarsınız.
3. Hazırladığınız JSON'u [Serçe Temaları sunucusundaki](https://serçe.com/sunucu/serce-temalari) **#tema-onay** kanalına, kod bloğu içinde mesaj olarak gönderin.
4. Ekip, gönderiminizi şemaya uygunluk ve okunabilirlik açısından elle inceler.
5. Onaylanırsa **Tema Botu**, temanızı otomatik olarak **#temalar** kanalına bir kart olarak paylaşır — herkes karttaki **Uygula** butonuyla tek tıkla deneyebilir, Ayarlar'a gitmesine gerek kalmaz.

Not: **Ayarlar → Tema**'daki sabit 7'lik liste (standart tema + Serçe'nin 6 resmi teması) sadece Serçe'nin kendi küratörlüğündeki temalardan oluşuyor. Topluluk gönderimleri onaylandığında oraya eklenmez — #temalar kanalından kart olarak sunulur, bu da istediğiniz kadar tema biriktirebilmemizi (Ayarlar'ı şişirmeden) sağlıyor.

## Neler kabul edilmez

- Şema dışındaki herhangi bir alan (bu zaten veritabanı seviyesinde otomatik reddedilir).
- Metin/arka plan kontrastı çok düşük, okunmasını zorlaştıran temalar.
- Uygunsuz isim/açıklama içeren gönderimler.

## Sorularınız için

Sunucudaki [#genel](https://serçe.com/sunucu/serce-temalari) kanalından sorabilir ya da bu depoda bir Issue açabilirsiniz.
