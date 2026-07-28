# Tema Şeması

Bir Serçe teması, sadece **renk**, **köşe yuvarlaklığı**, **kenarlık kalınlığı (stroke)**, **yazı kalınlığı (font-weight)**, **harf aralığı (tracking)**, **bulanıklık (blur)**, **parıltı rengi (glow)** ve **geçiş hızı (transition speed)** değerlerinden oluşan düz bir JSON dosyasıdır. Başka hiçbir alan, script, CSS veya kod kabul edilmez — bu, üçüncü taraf temaların uygulamanın geri kalanını hiçbir şekilde etkileyemeyeceğini garanti eder.

> **Yeni (bu sürüm):** harf aralığı, bulanıklık, parıltı rengi ve geçiş hızı token'ları eklendi — artık sadece renk/köşe/kenarlık değil, **butonların etrafında parlayan bir "glow"**, **başlıkların ne kadar sıkı/ferah durduğu**, **cam-efekti panellerin bulanıklık miktarı** ve **tüm uygulamanın geçiş animasyonlarının hızı** da temaya bağlı. Tüm alanları kullanan tam bir örnek için ana [README.md](./README.md#tüm-yeni-alanları-kullanan-tam-örnek) dosyasına bakın.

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
- `radius` — **opsiyonel**, adı tarihsel nedenlerle "radius" ama aslında köşe yuvarlaklığı + kenarlık kalınlığı + kenarlık asimetrisi (bevel) + kenarlık stili + yazı kalınlığı + harf aralığı + bulanıklık + parıltı rengi + geçiş hızı + seçim rengi + gradyan açısı + arkaplan dokusu (+ doku rengi + doku boşluğu) + yoğunluk olmak üzere **35 anahtardan** istediğiniz kadarını içerebilen genel bir "görünüm" objesi (aşağıya bakın). Boş obje (`{}`) veya alanın tamamen atlanması geçerlidir — bu durumda Serçe'nin varsayılan değerleri korunur.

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

### Kenarlık asimetrisi (bevel)

| Anahtar | Nerede kullanılır |
|---|---|
| `--stroke-bevel-light` | Kenarlığın üst + sol tarafı |
| `--stroke-bevel-dark` | Kenarlığın alt + sağ tarafı |

İkisi birden tanımlandığında, uygulamadaki standart (`border`, `border-t/-b/-l/-r`) kenarlıklar artık tek bir düz kalınlık yerine **üstte/solda ince, altta/sağda kalın** (veya tam tersi — hangi değeri hangi anahtara verdiğinize bağlı) asimetrik bir kalınlık alır. Bu, Windows95/Kahoot tarzı "basılabilir, kabartma" (3D embossed) buton hissi verir — ör. `--stroke-bevel-light: "1px"` + `--stroke-bevel-dark: "4px"` ile her kutu hafif kabartılmış görünür.

**Kasıtlı olarak sadece kalınlık — renk değil.** Kenarlık rengi hâlâ tek bir `--color-border`'dan geliyor; ayrı bir "bevel rengi" eklemek istemedik çünkü bu, uygulamanın bazı yerlerinde zaten var olan yarı-saydam beyaz kenarlık (`border-white/10` gibi) düzeltmeleriyle çakışma riski taşırdı. Sonuç: sade ama yine de belirgin bir 3B doku.

**İkisi de opsiyonel ve birbirinden bağımsız değil** — sadece biri tanımlanırsa (ör. sadece `--stroke-bevel-dark`), o taraf standart `--stroke-thin`/`--stroke-thick` yerine bu değeri kullanır, diğer taraf etkilenmez. Hiçbiri tanımlanmazsa (varsayılan), davranış tamamen eskisi gibi kalır — dört kenar da `--stroke-thin`/`--stroke-thick`'ten aynı kalınlığı alır.

**Değer formatı:** stroke ile aynı — sayı + `px`, `rem` veya `em`.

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

### Harf aralığı (tracking / letter-spacing)

| Anahtar | Karşılık geldiği Tailwind sınıfı |
|---|---|
| `--tracking-tight` | `tracking-tight` (başlıklar, sıkı/kompakt his) |
| `--tracking-wide` | `tracking-wide` |
| `--tracking-wider` | `tracking-wider` |
| `--tracking-widest` | `tracking-widest` (rozet/etiket gibi büyük harfli kısa metinler) |

**Değer formatı:** köşe yuvarlaklığıyla aynı birimler ama **negatif değerler de kabul edilir** (harfleri sıkıştırmak için). Örnek: `"-.03em"` (daha sıkı/teknolojik), `".08em"` (daha ferah/lüks).

```
^-?[0-9.]+(px|rem|em)$
```

### Bulanıklık (blur)

| Anahtar | Karşılık geldiği Tailwind sınıfı |
|---|---|
| `--blur-sm` | `blur-sm` / `backdrop-blur-sm` |
| `--blur-md` | `blur-md` / `backdrop-blur-md` |
| `--blur-xl` | `blur-xl` / `backdrop-blur-xl` |
| `--blur-2xl` | `blur-2xl` / `backdrop-blur-2xl` |
| `--blur-3xl` | `blur-3xl` / `backdrop-blur-3xl` |

Uygulamadaki modal/sheet arka planlarının "buzlu cam" (frosted glass) bulanıklık miktarını kontrol eder. **Değer formatı:** köşe yuvarlaklığıyla aynı — sayı + `px`/`rem`/`em`, negatif olamaz.

```
^[0-9.]+(px|rem|em)$
```

### Parıltı rengi (glow)

| Anahtar | Nerede kullanılır |
|---|---|
| `--glow-color` | Uygulamadaki TÜM standart gölgelerin (kart, buton, dropdown, modal — `shadow-sm`'den `shadow-2xl`'e kadar) rengi |

Varsayılanda gölgeler nötr siyahtır (`#0000001a` gibi düşük opaklıklı siyah). Bu anahtarı ayarlamak, mevcut hiçbir bileşene dokunmadan **tüm o gölgeleri seçtiğiniz renkte bir "parıltı"ya** çevirir — ör. marka renginizin yarı saydam bir tonu, kartların ve butonların altında hafif renkli bir ışıma bırakır.

**Değer formatı:** 6 veya 8 haneli hex (8 hanelisi alfa/saydamlık taşır — parıltı için genelde istenen budur) ya da `rgba(...)`. Saydamlık eklemeden düz `#rrggbb` de geçerlidir ama genelde çok baskın durur; `cc` (~%80), `99` (~%60) gibi alfa son eki önerilir.

```
^#[0-9a-f]{6}([0-9a-f]{2})?$
^rgba?\(
```

### Geçiş hızı (transition speed)

| Anahtar | Nerede kullanılır |
|---|---|
| `--transition-speed` | Uygulamadaki TÜM `duration-150/200/300/500/700` geçişlerine uygulanan çarpan |

Birim taşımayan, düz bir **çarpan** sayısıdır — mutlak bir süre değil. `1` = standart hız (dokunmamışsınız gibi), `0.5` = %50 daha hızlı/"keskin" bir his, `2` = iki kat daha yavaş/"sakin, lüks" bir his. Uygulamadaki TÜM geçişler (hover, açılış/kapanış, sheet kayması vb.) aynı çarpanla orantılı ölçeklenir — yani hızlı bir hover efekti ile yavaş bir panel açılışı arasındaki göreli fark korunur, sadece genel "tempo" değişir.

**Değer formatı:** `0.2` ile `4` arasında (dahil), noktalı ondalık sayı. Bu aralığın dışı (donmuş gibi görünen anlık geçişler veya can sıkıcı derecede yavaş geçişler) veritabanı seviyesinde reddedilir.

```
^[0-9]+(\.[0-9]+)?$   (ayrıca: 0.2 ≤ değer ≤ 4)
```

### Seçim rengi (text selection)

| Anahtar | Nerede kullanılır |
|---|---|
| `--selection-color` | Kullanıcı bir metni fareyle/parmakla seçtiğinde görünen vurgu rengi (tarayıcı varsayılanı yerine) |

**Değer formatı:** glow ile aynı — 6 veya 8 haneli hex (8 hanelisi alfa taşır) ya da `rgba(...)`.

```
^#[0-9a-f]{6}([0-9a-f]{2})?$
^rgba?\(
```

### Gradyan açısı

| Anahtar | Nerede kullanılır |
|---|---|
| `--gradient-angle` | Uygulama içindeki vurgu gradyanlarının (aktif sekme, aktif kanal pili, varsayılan avatar) yönü |

Vurgu renklerine dokunmadan aynı temayı bambaşka bir "akış" hissi ile sunar — ör. çapraz (`45deg`) vs yatay (`0deg`) geçişler.

**Değer formatı:** `"Ndeg"` biçiminde, 0 ile 360 arası (dahil) tam sayı.

```
^[0-9]+deg$   (ayrıca: 0 ≤ değer ≤ 360)
```

### Kenarlık stili

| Anahtar | Nerede kullanılır |
|---|---|
| `--border-style` | Standart (`border`, `border-2`) kenarlıkların çizgi stili |

**Değer formatı:** kapalı bir liste — sadece üç değerden biri kabul edilir.

```
solid | dashed | dotted
```

Not: uygulamanın kendi kasıtlı `border-dashed`/`border-dotted` kullanımları (ör. boş-durum kutuları) bu ayardan etkilenmez — sadece düz `border`/`border-2` sınıflarını hedefler.

### Arkaplan dokusu

| Anahtar | Nerede kullanılır |
|---|---|
| `--bg-pattern` | Sadece sayfa zemininde DEĞİL — kanal listesi, üye paneli, sohbet arka planı, ayar/boost/başarım/sticker kartları dahil uygulamanın TÜM "kutu" yüzeylerinde görünen hafif, dahili bir doku katmanı |
| `--bg-pattern-color` | Dokunun çizgi/nokta rengi — opsiyonel, tanımlanmazsa her desenin kendi nötr beyaz-yarısaydam tonu kullanılır |
| `--bg-pattern-size` | Dokunun boşluğu/aralığı (tüm desenler için tek, ortak bir kaydırıcı) — opsiyonel, tanımlanmazsa her desenin kendi doğal aralığı kullanılır |

**Kullanıcıdan asla dışarıdan bir URL veya görsel kabul edilmez** — sadece önceden tanımlı, kapalı bir isim listesinden seçim yapılır; Serçe bu ismi kendi dahili gradyan desenine çözer.

**7 desen seçeneği:**

| Değer | Görünüm | Varsayılan aralık |
|---|---|---|
| `none` | Doku yok (varsayılan) | — |
| `dots` | Noktalar — ince nokta kafesi | 22px |
| `grid` | Izgara — ince yatay+dikey çizgiler | 28px |
| `diagonal` | Çapraz çizgi — tek yönlü (45°) ince çizgiler | 14px |
| `crosshatch` | Çift çapraz — iki yönde (45°/-45°) kesişen çizgiler, "kafes" hissi | 16px |
| `horizontal` | Yatay çizgiler | 20px |
| `vertical` | Dikey çizgiler | 20px |

**Değer formatı:**

```
--bg-pattern:       none | dots | grid | diagonal | crosshatch | horizontal | vertical   (kapalı liste)
--bg-pattern-color: #rrggbb veya #rrggbbaa veya rgba(...)   (glow/seçim rengiyle aynı format)
--bg-pattern-size:  Npx / Nrem / Nem   (kalınlık/radius alanlarıyla aynı uzunluk formatı)
```

> **v3 düzeltmesi:** İlk sürümde `dots`/`grid` desenleri gerçek uygulamada (yalnızca `body` zemininde değil, kart/panel yüzeylerinde de) görünmüyordu — sadece `diagonal` çalışıyordu. Kök sebep: eski değerler CSS'in `background` KISALTMA özelliğine özgü bir `<position>/<size>` eki taşıyordu, ama kart/panel kuralları bu ekin GEÇERSİZ olduğu `background-image` özelliğini kullanıyordu — geçersiz değer, tüm katmanı sessizce iptal ediyordu. `dots`/`grid` artık ayrı bir `background-size` mekanizmasıyla, diğer desenler ise kendi kendine döşenen `repeating-linear-gradient` durak-uzunluklarıyla çalışıyor; hiçbiri artık `<position>/<size>` eki taşımıyor.

### Yoğunluk (density)

| Anahtar | Nerede kullanılır |
|---|---|
| `--density-scale` | SADECE mesaj satırı ve kanal listesi satırının dikey boşluğunu ölçekler |

Uygulama genelindeki diğer onlarca padding/boşluk değerine **kasıtlı olarak dokunulmaz** — bunlar işlevsel yerleşimi (buton/ikon hizası, dokunma hedefleri) taşıdığı için genel bir ölçekleme riskli olurdu. Bu yüzden kapsam bilinçli olarak sadece bu iki satıra daraltıldı.

**Değer formatı:** `0.7` ile `1.3` arası (dahil), noktalı ondalık sayı. `1` = standart (dokunmamışsınız gibi), `<1` = daha sıkı/kompakt, `>1` = daha ferah.

```
^[0-9]+(\.[0-9]+)?$   (ayrıca: 0.7 ≤ değer ≤ 1.3)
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

Bu 6 resmi temanın dışında, **sadece belirli yeni alanları göstermek için** iki bağımsız örnek dosya da eklendi (uygulamada yayında değil, yalnızca referans amaçlı):

- [`nebula-glow.json`](./examples/nebula-glow.json) — turuncu/mor neon "glow" gölgeler, sıkı tracking'li iri başlıklar, güçlü buzlu-cam bulanıklığı ve standarttan %70 daha yavaş/"sakin" geçiş hızı
- [`kabartma-buton.json`](./examples/kabartma-buton.json) — `--stroke-bevel-light`/`--stroke-bevel-dark` ile Windows95/Kahoot tarzı "basılabilir, kabartma" (3D embossed) buton kenarlığı örneği
- [`detay-vitrini.json`](./examples/detay-vitrini.json) — en yeni alanların (seçim rengi, gradyan açısı, kenarlık stili, arkaplan dokusu + rengi + boşluğu, yoğunluk) hepsini bir arada gösteren örnek

## `radius` değerlerinin sınırı yok — aşırı büyük değerler "hap" şekli üretir

`--radius*` anahtarları için üst sınır yok, sadece `^[0-9.]+(px|rem|em)$` formatı zorunlu. Bir öğenin gerçek yüksekliğinden büyük herhangi bir değer (ör. `999px`) o öğeyi otomatik olarak tam kapsül/hap şekline sokar — bu, ayrı bir "tam yuvarlak" anahtarı icat etmeden aynı 7 radius token'ıyla elde ediliyor. `luna-mavi.json` bunun canlı örneği.
