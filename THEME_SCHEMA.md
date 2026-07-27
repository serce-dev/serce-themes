# Tema Şeması

Bir Serçe teması, sadece **renk** ve **köşe yuvarlaklığı (radius)** değerlerinden oluşan düz bir JSON dosyasıdır. Başka hiçbir alan, script, CSS veya kod kabul edilmez — bu, üçüncü taraf temaların uygulamanın geri kalanını hiçbir şekilde etkileyemeyeceğini garanti eder.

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
- `radius` — **opsiyonel**, aşağıdaki 7 anahtardan istediğiniz kadarını içerebilen obje. Boş obje (`{}`) veya alanın tamamen atlanması geçerlidir — bu durumda Serçe'nin varsayılan köşe yuvarlaklığı korunur.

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

```
^[0-9.]+(px|rem|em)$
```

## Neden bu kadar kısıtlı?

Serçe'nin standart tasarımı (Mor Gece paleti) hiçbir zaman bozulmamalı — kullanıcı bir temayı beğenmezse Ayarlar'dan veya bildirim üzerinden tek tıkla anında varsayılana dönebilmeli. Bunu garanti edebilmek için temalar **hiçbir zaman** CSS dosyasını değiştirmez; yalnızca yukarıdaki 20 CSS değişkeninin değerini `document.documentElement` üzerinde satır-içi olarak günceller. Şema dışına çıkan (ör. bilinmeyen bir anahtar, `url()` içeren bir değer, script) her gönderim veritabanı seviyesinde reddedilir.

## Kontrast ve okunabilirlik rehberi

İlk tema turunda, bazı temalar uygulandığında kartların/kenarlıkların üstüne "beyaz bir film çekilmiş gibi" ve ikincil metinlerin soluk göründüğü bir sorun yaşandı. Kök sebep düzeltildi (kart/kenarlık/ikincil-metin artık gerçekten sizin `--color-surface` / `--color-border` / `--color-muted` renklerinizden türüyor), ama bunun iyi görünmesi büyük ölçüde **sizin seçtiğiniz renklerin birbirinden yeterince ayrışmasına** bağlı. Tema gönderirken:

- **`--color-bg`, `--color-surface` ve `--color-surface-2` birbirinden gözle görülür şekilde farklı olsun** (aynı tonun 3 varyasyonu yeterli — ama hepsi neredeyse aynı renkse kartlar arka planla birleşir).
- **`--color-border`, arka plandan belirgin şekilde ayrışsın** — çok yakın tonlar kenarlıkları görünmez kılar.
- **`--color-text` / `--color-muted`, `--color-bg`'ye karşı yeterli kontrastta olsun.** Koyu bir arka plan seçtiyseniz açık metin, açık bir arka plan seçtiyseniz koyu metin kullanın — WCAG AA hedefi: normal metin için en az 4.5:1 kontrast oranı.
- **`--color-muted`, `--color-text`'ten biraz daha soluk ama yine de okunabilir olmalı** — ikisi neredeyse aynıysa hiyerarşi kaybolur; aradaki fark çok büyükse ikincil metin okunaksız olur.
- Açık (light) temalarda özellikle dikkatli olun: `--color-text`/`--color-border`/`--color-muted` mutlaka koyu tonlar olmalı — bunlar açık kalırsa (koyu tema alışkanlığıyla) metin ve kenarlıklar arka planla neredeyse aynı renk olur.

[`examples/`](./examples)'daki 6 tema, hem koyu hem açık paletlerde bu dengeyi nasıl kurduğumuzu gösteriyor — özellikle [`vintage-krem.json`](./examples/vintage-krem.json) açık bir temanın nasıl kurulacağına iyi bir referans.

## Örnekler

[`examples/`](./examples) klasöründe, Serçe'nin resmi tema galerisinde yayında olan 6 gerçek tema, bu şemaya birebir uygun örnekler olarak bulunuyor:

- [`gece-mavisi.json`](./examples/gece-mavisi.json)
- [`kizil-alev.json`](./examples/kizil-alev.json)
- [`orman-yesili.json`](./examples/orman-yesili.json)
- [`retro-terminal.json`](./examples/retro-terminal.json) — radius alanının nasıl kullanıldığına dair örnek (tamamen köşeli görünüm)
- [`pastel-bulut.json`](./examples/pastel-bulut.json) — radius alanının kısmi kullanımına örnek
- [`vintage-krem.json`](./examples/vintage-krem.json) — açık (light) bir temanın nasıl kurulacağına örnek, büyütülmüş radius ile dokulu/retro görünüm
