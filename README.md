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

## 🆕 Yeni: parıltı, bulanıklık, harf aralığı ve geçiş hızı

Tema şeması 4 yeni alanla genişledi — artık sadece renk/köşe/kenarlık değil, aşağıdakiler de bir temanın parçası:

| Yeni yetenek | Ne değişiyor |
|---|---|
| **Parıltı (`--glow-color`)** | Uygulamadaki TÜM kart/buton/dropdown gölgelerinin rengi — nötr siyah yerine kendi marka renginizin yarı saydam bir tonu, her yüzeyin altında hafif bir "ışıma" bırakır. |
| **Harf aralığı (`--tracking-*`)** | Başlıkların/rozetlerin harfleri arası boşluk — negatif değer daha sıkı/teknolojik, pozitif değer daha ferah/lüks bir his verir. |
| **Bulanıklık (`--blur-*`)** | Modal ve sheet arkalarındaki "buzlu cam" efektinin yoğunluğu. |
| **Geçiş hızı (`--transition-speed`)** | Tüm hover/açılış/kapanış animasyonlarının hızını tek bir çarpanla ölçekler (`0.5` = %50 daha hızlı, `2` = iki kat daha yavaş) — göreli hız farkları korunarak. |

Hepsi **tamamen opsiyonel** ve additive-only: tanımlamazsanız hiçbir şey değişmez, standart Mor Gece tasarımı milim etkilenmez. Her birinin tam kural/regex açıklaması için [THEME_SCHEMA.md](./THEME_SCHEMA.md)'ye bakın; aşağıda hepsini birlikte kullanan tam bir örnek var.

## 🆕 Yeni: kenarlık asimetrisi (bevel) + kod yazmadan tema oluşturma

İki yeni geliştirme daha eklendi:

- **Kenarlık asimetrisi (`--stroke-bevel-light` / `--stroke-bevel-dark`)** — kenarlığın üst+sol tarafı ile alt+sağ tarafına farklı kalınlık verilebiliyor. Bu, Windows95/Kahoot tarzı "basılabilir, kabartma" (3D embossed) buton hissi yaratıyor. Kasıtlı olarak sadece **kalınlık** — renk hâlâ tek bir `--color-border`'dan geliyor, ayrı bir bevel rengi eklemedik (bkz. [THEME_SCHEMA.md](./THEME_SCHEMA.md#kenarlık-asimetrisi-bevel) için gerekçe). Örnek: [`examples/kabartma-buton.json`](./examples/kabartma-buton.json).
- **"Kolay Mod" — kod yazmadan tema oluşturma.** Artık JSON hiç bilmeseniz de olur: Serçe uygulamasında **#tema-onay** kanalındaki **Tema Gönder** butonuna bastığınızda açılan pencere varsayılan olarak "Kolay Mod"da açılıyor — renk seçiciler, kaydırıcılar ve checkbox'larla temanızı görsel olarak kurup canlı bir mini önizlemede anında görebiliyorsunuz. Deneyimli kullanıcılar için ham JSON yapıştırma seçeneği ("JSON" sekmesi) hâlâ duruyor; ikisi de aynı doğrulama kurallarından geçip aynı şekilde ekibe gönderiliyor. Bu depo ve şema, iki yol için de aynı kalıyor — Kolay Mod sadece aynı JSON'u üretmenin görsel bir yolu.

## 🆕 Yeni: seçim rengi, gradyan açısı, kenarlık stili, arkaplan dokusu (+ rengi + boşluğu), yoğunluk

Şema 7 alan daha kazandı — toplam 35 alan oldu. Hepsi yine **tamamen opsiyonel** ve additive-only:

| Yeni yetenek | Ne değişiyor |
|---|---|
| **Seçim rengi (`--selection-color`)** | Metni fare ile seçtiğinizde (mavi/gri) arkaplanın rengi — kendi vurgu renginizle eşleştirebilirsiniz. |
| **Gradyan açısı (`--gradient-angle`)** | Aktif kanal/sunucu pilleri ve avatar halkalarındaki gradyanın yönü (0–360°) — dikey, yatay veya çapraz akış. |
| **Kenarlık stili (`--border-style`)** | Standart kenarlıkların çizgi tipi: düz, kesikli (`dashed`) veya noktalı (`dotted`). |
| **Arkaplan dokusu (`--bg-pattern`)** | Uygulamanın TÜM "kutu" yüzeylerinde (kanal listesi, üye paneli, sohbet arka planı, ayar/boost/başarım/sticker kartları) görünen ince bir doku — **7 seçenek**: yok, noktalar, ızgara, çapraz çizgi, çift çapraz ("kafes"), yatay çizgiler, dikey çizgiler. Rastgele URL/görsel asla kabul edilmez, güvenlik gereği. |
| **Doku rengi (`--bg-pattern-color`)** | `--bg-pattern`in çizgi/nokta rengi — opsiyonel, tanımlanmazsa her desenin kendi nötr beyaz-yarısaydam tonu kullanılır. |
| **Doku boşluğu (`--bg-pattern-size`)** | Desenin aralığı/sıklığı — tüm desenler için ortak, tek bir uzunluk değeri (ör. `12px` daha sık, `40px` daha seyrek). |
| **Yoğunluk (`--density-scale`)** | Mesaj ve kanal satırlarının dikey boşluğunu 0.7–1.3 arası ölçekler — daha sık ("kompakt") veya daha ferah bir liste. |

Tam kural/regex açıklaması için [THEME_SCHEMA.md](./THEME_SCHEMA.md); hepsini birlikte kullanan örnek: [`examples/detay-vitrini.json`](./examples/detay-vitrini.json).

**Düzeltme (2 tur halinde):** `--bg-pattern` ilk sürümünde sadece sayfanın en dış zemininde (`body`) uygulanıyordu — uygulamanın gerçek arayüzünde bu alan neredeyse tamamen kanal listesi/sohbet/üye paneli gibi "kutular" tarafından kaplandığı için doku pratikte hiç görünmüyordu; bu düzeltildi, doku artık bu kutuların kendi arka planına da uygulanıyor. Ardından ikinci bir bug daha bulundu: `dots`/`grid` desenleri o kutularda HÂLÂ görünmüyordu (sadece `diagonal` çalışıyordu) — kök sebep, eski değerlerin CSS'in `background` kısaltmasına özgü bir boyut eki taşıyıp `background-image` özelliğinde geçersiz sayılmasıydı. Bu da düzeltildi ve aynı zamanda 3 yeni desen (`crosshatch`/`horizontal`/`vertical`) + ayarlanabilir boşluk (`--bg-pattern-size`) eklendi.

Bununla birlikte, uygulama içindeki **Kolay Mod** tema oluşturucusu da yeniden tasarlandı: önizleme artık kontrol kutusunun **sağında, ayrı ve dikey ortalanmış bir panelde**, tüm yeni+eski alanları aynı anda gösteren zengin bir mini arayüz mockup'ı olarak duruyor; her kaydırıcı/seçicinin altında ne değiştirdiğini anlatan kısa bir açıklama var; köşe yuvarlaklığı kaydırıcısındaki eski "ani sıçrama" hissi düzeltildi (artık uçtan uca pürüzsüz ve çeşitli); ve tema gönderme penceresinin üstündeki kalın gradyan şerit kaldırılıp daha sakin/düz bir başlığa çevrildi. Arkaplan dokusu seçici de JSON hiç bilmeyenler için tüm 7 deseni, bir boşluk kaydırıcısını ve opsiyonel bir renk seçiciyi Kolay Mod'a taşıdı — canlı önizleme panelinde anında görülebiliyor.

## Tüm özelleştirilebilir alanlar (48 anahtar: 13 renk + 35 "radius")

Aşağıdaki tablo, bugüne kadar eklenen HER alanı kategori kategori listeler. Hepsi aynı iki objede (`colors`/`radius`) yaşar, hepsi opsiyoneldir, ve hepsi **serbestçe birlikte kullanılabilir** — aralarında herhangi bir kısıtlama/bağımlılık yok (tek istisna: `--bg-pattern` `none` ise `--bg-pattern-color`/`--bg-pattern-size` görünür bir etki yaratmaz, ama göndermeniz yine de hatasız kabul edilir).

| Kategori | Alanlar | Sayı |
|---|---|---|
| **Renkler** (`colors`) | `--color-bg`, `--color-surface`, `--color-surface-2`, `--color-border`, `--color-text`, `--color-muted`, `--color-accent`, `--color-accent-glow`, `--color-secondary`, `--color-cyber`, `--color-success`, `--color-warning`, `--color-danger` | 13 |
| **Köşe yuvarlaklığı** | `--radius`, `--radius-sm`, `--radius-md`, `--radius-lg`, `--radius-xl`, `--radius-2xl`, `--radius-3xl` | 7 |
| **Kenarlık** | `--stroke-thin`, `--stroke-thick`, `--stroke-bevel-light`, `--stroke-bevel-dark`, `--border-style` | 5 |
| **Yazı kalınlığı** | `--font-weight-normal/medium/semibold/bold/extrabold/black` | 6 |
| **Harf aralığı** | `--tracking-tight/wide/wider/widest` | 4 |
| **Bulanıklık** | `--blur-sm/md/xl/2xl/3xl` | 5 |
| **Efektler** | `--glow-color`, `--transition-speed`, `--selection-color`, `--gradient-angle` | 4 |
| **Arkaplan dokusu** | `--bg-pattern`, `--bg-pattern-color`, `--bg-pattern-size` | 3 |
| **Yoğunluk** | `--density-scale` | 1 |

Örnek "tarifler" — bunlar sadece fikir vermek için, sayısız kombinasyondan birkaçı:

- **"Retro terminal"**: keskin köşeler (`--radius: 0px`) + kalın stroke + `--bg-pattern: horizontal` (CRT tarama çizgisi hissi)
- **"Kahoot/oyun makinesi"**: dolgun köşeler + bevel (kabartma buton) + `--bg-pattern: dots`
- **"Windows XP Luna"**: 999px "hap" radius + parlak kenarlık + `--bg-pattern: none`
- **"Mimari plan/blueprint"**: `--bg-pattern: grid` + geniş `--bg-pattern-size` + soğuk mavi-cyan palet
- **"Kafes/örgü"**: `--bg-pattern: crosshatch` + dar `--bg-pattern-size` + koyu palet

En yeni alanların (seçim rengi, gradyan açısı, kenarlık stili, arkaplan dokusu + rengi + boşluğu, yoğunluk) hepsini bir arada gösteren, veritabanına karşı doğrulanmış örnek için: [`examples/detay-vitrini.json`](./examples/detay-vitrini.json); eski nesil alanların (parıltı/bulanıklık/harf aralığı/geçiş hızı) örneği için [`examples/nebula-glow.json`](./examples/nebula-glow.json).

## Nasıl çalışır (kısaca)

- Bir tema, yalnızca **renk**, **köşe yuvarlaklığı**, **kenarlık kalınlığı (stroke)**, **kenarlık stili**, **yazı kalınlığı**, **harf aralığı**, **bulanıklık**, **parıltı rengi**, **geçiş hızı**, **seçim rengi**, **gradyan açısı**, **arkaplan dokusu (+ rengi)** ve **yoğunluk** değerlerinden oluşan düz bir JSON'dur — kod, script veya başka hiçbir şey çalıştırılmaz.
- Şema dışına çıkan her gönderim veritabanı seviyesinde (Postgres trigger) otomatik reddedilir — bu, uygulamanın geri kalanının **hiçbir zaman** etkilenmeyeceğini garanti eder.
- Bir tema uygulandığında değişen tek şey, tarayıcıda `document.documentElement` üzerine satır-içi yazılan birkaç CSS değişkenidir; hiçbir dosya değişmez. Bu yüzden varsayılana dönüş her zaman anlık ve kayıpsızdır.
- Yayınlanmadan önce her gönderim ekip tarafından elle incelenir. Onaylanan her tema, **Tema Botu** tarafından otomatik olarak [Serçe Temaları sunucusundaki](https://serçe.com/sunucu/serce-temalari) **#temalar** kanalına bir kart olarak paylaşılır — karttaki **Uygula** butonuna basmak, Ayarlar'a gitmeden temayı anında dener.
- **Ayarlar → Tema**'da sadece Serçe'nin 6 resmi teması listelenir; diğer onaylı topluluk temaları #temalar kanalından (kart + Uygula butonu ile) alınır.

Tam şema ve doğrulama kuralları için: [THEME_SCHEMA.md](./THEME_SCHEMA.md)

## Canlı önizleme paneli

Temanızı göndermeden önce nasıl göründüğünü görmek ister misiniz? [`preview/index.html`](./preview/index.html) — tek bir HTML dosyası, hiçbir kurulum gerekmez — solda JSON'unuzu düzenlerken sağda Serçe arayüzünün gerçek CSS değişkenleriyle çalışan bir mock önizlemede anında sonucu gösterir. Doğrulama kuralları Serçe'nin veritabanındaki `validate_theme_payload` fonksiyonuyla birebir aynıdır; hiçbir şey herhangi bir sunucuya gönderilmez. Bu depoyu klonlayıp dosyayı doğrudan tarayıcınızda açmanız yeterli (GitHub Pages etkinse barındırılan sürüm için `preview/` yolunu kullanın).

## Kısa örnek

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

## Tüm yeni alanları kullanan tam örnek

Aşağıdaki JSON, hem eski (renk/köşe/kenarlık/yazı kalınlığı) hem yeni (harf aralığı/bulanıklık/parıltı/geçiş hızı) alanların **hepsini** bir arada gösterir — kopyalayıp [canlı önizleme panelinde](./preview/index.html) doğrudan deneyebilirsiniz. Aynı JSON, çalışan bir örnek olarak [`examples/nebula-glow.json`](./examples/nebula-glow.json) dosyasında da duruyor.

```json
{
  "name": "Nebula Glow",
  "colors": {
    "--color-bg": "#0a0518",
    "--color-surface": "#150c2e",
    "--color-surface-2": "#1f1240",
    "--color-border": "#6d3fd1",
    "--color-text": "#f3ecff",
    "--color-muted": "#a996d1",
    "--color-accent": "#ff7a1a",
    "--color-accent-glow": "#ffb066",
    "--color-secondary": "#c026d3",
    "--color-cyber": "#8b5cf6",
    "--color-success": "#22c55e",
    "--color-warning": "#f59e0b",
    "--color-danger": "#ef4444"
  },
  "radius": {
    "--radius": "1rem",
    "--radius-lg": "1.25rem",
    "--radius-2xl": "1.75rem",
    "--stroke-thin": "1.5px",
    "--stroke-thick": "3px",
    "--font-weight-bold": "800",
    "--tracking-tight": "-.04em",
    "--tracking-widest": ".18em",
    "--blur-md": "22px",
    "--blur-xl": "34px",
    "--glow-color": "#ff7a1acc",
    "--transition-speed": "1.7"
  }
}
```

**Hangi değer neyi değiştiriyor:**

| Alan | Değer | Etkisi |
|---|---|---|
| `colors.*` | (13 renk) | Zemin/yüzey/kenarlık/metin/vurgu renkleri — bu temada koyu uzay zemini + turuncu/mor neon vurgu paleti. |
| `--radius`, `--radius-lg`, `--radius-2xl` | `1rem` / `1.25rem` / `1.75rem` | Kart/buton/modal köşe yuvarlaklığı — orta-yumuşak, aşırı köşeli veya aşırı yuvarlak değil. |
| `--stroke-thin`, `--stroke-thick` | `1.5px` / `3px` | Standart ve kalın (`border-2`) kenarlık çizgi kalınlığı — standarttan biraz daha belirgin. |
| `--font-weight-bold` | `800` | `font-bold` kullanan tüm metinler (başlıklar, butonlar) standarttan daha kalın görünür. |
| `--tracking-tight` | `-.04em` | Sıkı harf aralıklı başlıklar — daha "teknolojik/keskin" bir his. |
| `--tracking-widest` | `.18em` | Geniş harf aralıklı rozet/etiket metinleri — daha "gösterişli/lüks" bir his. |
| `--blur-md`, `--blur-xl` | `22px` / `34px` | Modal ve sheet arkalarındaki buzlu-cam bulanıklığı standarttan belirgin şekilde daha yoğun. |
| `--glow-color` | `#ff7a1acc` (turuncu, ~%80 opak) | Uygulamadaki TÜM standart gölgeler (kart, buton, dropdown) nötr siyah yerine turuncu bir "parıltı" alır. |
| `--transition-speed` | `1.7` | Tüm hover/açılış/kapanış geçişleri standarttan %70 daha yavaş — daha "sakin/dramatik" bir tempo. |

Yayında olan 6 temanın tam JSON'ları için [`examples/`](./examples) klasörüne bakın.

## Kendi temanızı gönderin

Adım adım rehber için [CONTRIBUTING.md](./CONTRIBUTING.md)'a bakın. Özetle: JSON'unuzu hazırlayın → [Serçe Temaları sunucusundaki](https://serçe.com/sunucu/serce-temalari) **#tema-onay** kanalına gönderin → ekip inceler → onaylanırsa herkes için **Ayarlar → Tema**'da görünür olur.

## Bu depo ne değildir

Bu, çalıştırılabilir bir paket değil — sadece şema dokümantasyonu ve örnek JSON dosyaları içerir. Temalar Serçe'nin kendi veritabanında saklanır ve uygulama içinden yönetilir.

## Lisans

MIT — ayrıntılar için [LICENSE](./LICENSE) dosyasına bakın.
