# Tema Şeması

Bir Serçe teması, sadece **renk**, **köşe yuvarlaklığı**, **kenarlık kalınlığı (stroke)** ve **yazı kalınlığı (font-weight)** değerlerinden oluşan düz bir JSON dosyasıdır. Başka hiçbir alan, script, CSS veya kod kabul edilmez — bu, üçüncü taraf temaların uygulamanın geri kalanını hiçbir şekilde etkileyemeyeceğini garanti eder.

Doğrulama hem sunucu tarafında (Postgres `BEFORE INSERT/UPDATE` trigger'ı, `validate_theme_payload`) hem de üzerinde tanımlıdır — yani doğrudan veritabanına yazılsa bile bu kurallar atlanamaz.

## Üst seviye alanlar

```json
{
  "name": "Tema İsmi",
  "colors": { "...": "..." },
  "radius": { "...": "..." }
}
```

- `name` — string, tema adı (sunucudaki #tema-onay kanalına gönderirken kullanılır, veritabanı alanı ayrı tutulur).
- `colors` — **zorunlu**, aşağıdaki 13 anahtardan istediğiniz kadarını içerebilen obje.
- `radius` — **opsiyonel**, adı tarihsel nedenlerle "radius" ama aslında köşe yuvarlaklığı + kenarlık kalınlığı + yazı kalınlığı olmak üzere 15 anahtardan istediğiniz kadarını içerebilen genel bir "görünüm" objesi (aşağıya bakın). Boş obje (`{}`) veya alanın tamamen atlanması geçerlidir — bu durumda Serçe'nin varsayılan değerleri korunur.

Şemada olmayan bir tema, otomatik yayınlanmaz; **her gönderim yayınlanmadan önce ekip tarafından elle incelenir** (bkz. [CONTRIBUTING.md](./CONTRIBUTING.md)).

## `colors` — izin verilen anahtarlar

| Anahtar | Nerede kullanılır |
|---|---|
| `--color-bg` | Sayfa/uygulama arka planı |
| `--color-surface` | Kart, panel, modal yüzeyleri |
| `--color-surface-2` | İkincil yüzey (input, hover zemini) |
| `--color-border` | Kenarlık çizgileri |
| `--color-text` | Ana metin rengi |
| `--color-muted` | İkincil/soluk metin |
| `--color-accent` | Marka vurgu rengi (butonlar, aktif durumlar) |
| `--color-accent-glow` | Vurgu renginin parlak/glow tonu |
| `--color-secondary` | İkincil vurgu rengi |
| `--color-cyber` | Üçüncül/dekoratif vurgu rengi |
| `--color-success` | Başarı durumları (yeşil ton beklenir) |
| `--color-warning` | Uyarı durumları |
| `--color-danger` | Hata/tehlike durumları |

**Değer formatı:** `#rrggbb` (6 haneli hex, büyük/küçük harf fark etmez) veya `rgba(...)` / `rgb(...)`. Kısaltılmış hex (`#fff`), isimli renkler (`red`), `hsl()`, CSS değişkenleri veya başka hiçbir format kabul edilmez.

```
^#[0-9a-f]{6}$
^rgba?\(
```

## `radius` — izin verilen anahtarlar

Bu obje üç grup anahtar kabul eder; hepsi opsiyoneldir ve birbirinden bağımsız kullanılabilir.

### Köşe yuvarlaklığı

| Anahtar | Nerede kullanılır |
|---|---|
| `--radius` | Genel/temel köşe yuvarlaklığı |
| `--radius-sm` | Küçük elemanlar (rozet, küçük buton) |
| `--radius-md` | Orta elemanlar |
| `--radius-lg` | Kartlar |
| `--radius-xl` | Büyük paneller |
| `--radius-2xl` | Modallar, geniş kartlar |
| `--radius-3xl` | En büyük yüzeyler |

**Değer formatı:** sayı + `px`, `rem` veya `em` birimi. Örnek: `"0.75rem"`, `"12px"`, `"0px"` (tamamen köşeli/retro görünüm için).

### Kenarlık kalınlığı (stroke)

| Anahtar | Nerede kullanılır |
|---|---|
| `--stroke-thin` | Uygulamadaki standart (`border`, `border-t/-b/-l/-r/-x/-y`) kenarlıklar |
| `--stroke-thick` | Zaten kalın çizilmiş (`border-2`) kenarlıklar |

**Değer formatı:** köşe yuvarlaklığıyla aynı — sayı + `px`, `rem` veya `em`. Örnek: `"2px"`, `"3px"`. Varsayılan `--stroke-thin` uygulamada `1px`'e karşılık gelir; `--stroke-thick` `2px`'e. Daha "dolgun/pofuduk" butonlar için bu iki değeri büyütmek yeterlidir — köşe yuvarlaklığına dokunmanıza gerek yok.

**İkisi birlikte için ortak regex:**

```
^[0-9.]+(px|rem|em)$
```

### Yazı kalınlığı (font-weight)

| Anahtar | Karşılık geldiği Tailwind sınıfı |
|---|---|
| `--font-weight-normal` | `font-normal` |
| `--font-weight-medium` | `font-medium` |
| `--font-weight-semibold` | `font-semibold` |
| `--font-weight-bold` | `font-bold` |
| `--font-weight-extrabold` | `font-extrabold` |
| `--font-weight-black` | `font-black` |

**Değer formatı:** `100`–`900` arası, yüzlük bir sayı (CSS `font-weight` standardı). Örnek: `"700"`, `"800"`. Uygulama genelinde en sık görülen sınıf `font-bold`dur — sadece `--font-weight-bold`'u büyütmek (ör. `"800"` veya `"900"`) bile belirgin bir "daha kalın/dolgun" his verir.

```
^[1-9]00$
```

## Neden bu kadar kısıtlı?

Serçe'nin standart tasarımı (Mor Gece paleti) hiçbir zaman bozulmamalı — kullanıcı bir temayı beğenmezse Ayarlar'dan veya bildirim üzerinden tek tıkla anında varsayılana dönebilmeli. Bunu garanti edebilmek için temalar **hiçbir zaman** CSS dosyasını değiştirmez; yalnızca yukarıdaki CSS değişkenlerinin değerini `document.documentElement` üzerinde satır-içi olarak günceller. Şema dışına çıkan (ör. bilinmeyen bir anahtar, `url()` içeren bir değer, script) her gönderim veritabanı seviyesinde reddedilir.

## Kontrast ve okunabilirlik rehberi

İlk tema turunda, bazı temalar uygulandığında kartların/kenarlıkların üstüne "beyaz bir film çekilmiş gibi" ve ikincil metinlerin soluk göründüğü bir sorun yaşandı. Kök sebep düzeltildi (kart/kenarlık/ikincil-metin artık gerçekten sizin `--color-surface` / `--color-border` / `--color-muted` renklerinizden türüyor), ama bunun iyi görünmesi büyük ölçüde **sizin seçtiğiniz renklerin birbirinden yeterince ayrışmasına** bağlı. Tema gönderirken:

- **`--color-bg`, `--color-surface` ve `--color-surface-2` birbirinden gözle görülür şekilde farklı olsun** (aynı tonun 3 varyasyonu yeterli — ama hepsi neredeyse aynı renkse kartlar arka planla birleşir).
- **`--color-border`, arka plandan belirgin şekilde ayrışsın** — çok yakın tonlar kenarlıkları görünmez kılar.
- **`--color-text` / `--color-muted`, `--color-bg`'ye karşı yeterli kontrastta olsun.** Koyu bir arka plan seçtiyseniz açık metin, açık bir arka plan seçtiyseniz koyu metin kullanın — WCAG AA hedefi: normal metin için en az 4.5:1 kontrast oranı.
- **`--color-muted`, `--color-text`'ten biraz daha soluk ama yine de okunabilir olmalı** — ikisi neredeyse aynıysa hiyerarşi kaybolur; aradaki fark çok büyükse ikincil metin okunaksız olur.
- Açık (light) temalarda özellikle dikkatli olun: `--color-text`/`--color-border`/`--color-muted` mutlaka koyu tonlar olmalı — bunlar açık kalırsa (koyu tema alışkanlığıyla) metin ve kenarlıklar arka planla neredeyse aynı renk olur.

[`examples/`](./examples)'daki 6 tema, hem koyu hem açık paletlerde bu dengeyi nasıl kurduğumuzu gösteriyor — özellikle [`luna-mavi.json`](./examples/luna-mavi.json) açık bir temanın nasıl kurulacağına iyi bir referans.

## Örnekler

[`examples/`](./examples) klasöründe, Serçe'nin resmi tema galerisinde yayında olan 6 gerçek tema, bu şemaya birebir uygun örnekler olarak bulunuyor:

- [`gece-mavisi.json`](./examples/gece-mavisi.json)
- [`kizil-alev.json`](./examples/kizil-alev.json)
- [`oyun-makinesi.json`](./examples/oyun-makinesi.json) — büyütülmüş radius + kalın kenarlık (`--stroke-thin: 3px`/`--stroke-thick: 5px`) + kalın metin ile "dolgun/pofuduk" buton görünümü örneği
- [`retro-terminal.json`](./examples/retro-terminal.json) — tamamen köşeli görünüm (`--radius*: 0px`) + kalın kenarlık (`--stroke-thin`/`--stroke-thick`) + kalın metin (`--font-weight-bold: 800`) örneği
- [`cizgi-roman.json`](./examples/cizgi-roman.json) — sıkı/küçük radius + parlak beyaz "mürekkep" kenarlık ile grafik-roman görünümü örneği
- [`luna-mavi.json`](./examples/luna-mavi.json) — açık (light) bir temanın nasıl kurulacağına örnek; tüm radius anahtarları `999px`'e ayarlanarak her buton/kart tamamen "hap" (pill) şekline getiriliyor — herhangi bir öğeyi kapsül biçimine sokmanın en basit yolu bu

## `radius` değerlerinin sınırı yok — aşırı büyük değerler "hap" şekli üretir

`--radius*` anahtarları için üst sınır yok, sadece `^[0-9.]+(px|rem|em)$` formatı zorunlu. Bir öğenin gerçek yüksekliğinden büyük herhangi bir değer (ör. `999px`) o öğeyi otomatik olarak tam kapsül/hap şekline sokar — bu, ayrı bir "tam yuvarlak" anahtarı icat etmeden aynı 7 radius token'ıyla elde ediliyor. `luna-mavi.json` bunun canlı örneği.
