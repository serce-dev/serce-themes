# Serçe Temaları

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/oyun-makinesi.png" alt="Serçe — Oyun Makinesi teması (dolgun/pofuduk stroke örneği)" width="100%" /><p align="center"><sub><b>Oyun Makinesi</b> — dolgun stroke + büyük radius</sub></p></td>
    <td width="50%"><img src="docs/screenshots/luna-mavi.png" alt="Serçe — Luna Mavi teması (999px hap radius örneği)" width="100%" /><p align="center"><sub><b>Luna Mavi</b> — 999px "hap" radius</sub></p></td>
  </tr>
</table>

**Serçe'nin topluluk tema sisteminin resmi şema, dokümantasyon ve örnek deposu.**

[Serçe](https://serçe.com), Türkiye için tasarlanmış bir topluluk platformudur — sunucular, sesli/görüntülü kanallar, roller, oyunlar ve daha fazlası. **Ayarlar → Tema**'dan, topluluk tarafından gönderilip onaylanmış temalardan birini tek tıkla uygulayabilir, istediğiniz an varsayılan Mor Gece temasına geri dönebilirsiniz.

Bu depo, kendi temanızı yapıp göndermek isteyenler için: tema JSON şemasını, doğrulama kurallarını ve 6 gerçek/yayında olan temayı örnek olarak içerir.

## Nasıl çalışır (kısaca)

- Bir tema, yalnızca **renk**, **köşe yuvarlaklığı**, **kenarlık kalınlığı (stroke)** ve **yazı kalınlığı** değerlerinden oluşan düz bir JSON'dur — kod, script veya başka hiçbir şey çalıştırılmaz.
- Şema dışına çıkan her gönderim veritabanı seviyesinde (Postgres trigger) otomatik reddedilir — bu, uygulamanın geri kalanının **hiçbir zaman** etkilenmeyeceğini garanti eder.
- Bir tema uygulandığında değişen tek şey, tarayıcıda `document.documentElement` üzerine satır-içi yazılan birkaç CSS değişkenidir; hiçbir dosya değişmez. Bu yüzden varsayılana dönüş her zaman anlık ve kayıpsızdır.
- Yayınlanmadan önce her gönderim ekip tarafından elle incelenir. Onaylanan her tema, **Tema Botu** tarafından otomatik olarak [Serçe Temaları sunucusundaki](https://serçe.com/sunucu/serce-temalari) **#temalar** kanalına bir kart olarak paylaşılır — karttaki **Uygula** butonuna basmak, Ayarlar'a gitmeden temayı anında dener.
- **Ayarlar → Tema**'da sadece Serçe'nin 6 resmi teması listelenir; diğer onaylı topluluk temaları #temalar kanalından (kart + Uygula butonu ile) alınır.

Tam şema ve doğrulama kuralları için: [THEME_SCHEMA.md](./THEME_SCHEMA.md)

## Canlı önizleme paneli

Temanızı göndermeden önce nasıl göründüğünü görmek ister misiniz? [`preview/index.html`](./preview/index.html) — tek bir HTML dosyası, hiçbir kurulum gerekmez — solda JSON'unuzu düzenlerken sağda Serçe arayüzünün gerçek CSS değişkenleriyle çalışan bir mock önizlemede anında sonucu gösterir. Doğrulama kuralları Serçe'nin veritabanındaki `validate_theme_payload` fonksiyonuyla birebir aynıdır; hiçbir şey herhangi bir sunucuya gönderilmez. Bu depoyu klonlayıp dosyayı doğrudan tarayıcınızda açmanız yeterli (GitHub Pages etkinse barındırılan sürüm için `preview/` yolunu kullanın).

## Örnek

```json
{
  "name": "Gece Mavisi",
  "colors": {
    "--color-bg": "#060a14",
    "--color-accent": "#3b82f6",
    "--color-text": "#eef2fb"
  },
  "radius": {}
}
```

Yayında olan 6 temanın tam JSON'ları için [`examples/`](./examples) klasörüne bakın.

## Kendi temanızı gönderin

Adım adım rehber için [CONTRIBUTING.md](./CONTRIBUTING.md)'a bakın. Özetle: JSON'unuzu hazırlayın → [Serçe Temaları sunucusundaki](https://serçe.com/sunucu/serce-temalari) **#tema-onay** kanalına gönderin → ekip inceler → onaylanırsa herkes için **Ayarlar → Tema**'da görünür olur.

## Bu depo ne değildir

Bu, çalıştırılabilir bir paket değil — sadece şema dokümantasyonu ve örnek JSON dosyaları içerir. Temalar Serçe'nin kendi veritabanında saklanır ve uygulama içinden yönetilir.

## Lisans

MIT — ayrıntılar için [LICENSE](./LICENSE) dosyasına bakın.
