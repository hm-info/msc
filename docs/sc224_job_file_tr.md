---
title: SC224 — İş Dosyası Rehberi
lang: tr
pdf: msc-sc224-job-file-tr.pdf
---

# SC224 — İş Dosyası Rehberi

<div class="document-tools" markdown="1">
[English](sc224_job_file_en.md) · **[PDF indir](downloads/msc-sc224-job-file-tr.pdf)**
</div>

Bu rehber, **MSC arayüzü kullanılan SC224** (DV411 vidalama istasyonlu makine) iş dosyasını açıklar. Her veri satırı bir kesilecek parçayı, aynı çubuk numarasını taşıyan satırlar ise aynı çubuktan üretilecek parçaları temsil eder. Freze, kertme, delme ve vidalama işlemlerinin bilgisi `nccode` alanında **12 karakterlik bloklarla** taşınır.

## Dosyanın alanları

Dosyada **30 sütun** bulunur:

```text
id;ksn;ksnbar;ktn;ktnbar;l;r;code;info;width;height;trolley;box;orientation;reinf;reinfbar;pos;prono;offno;agent;customer;date;nccode;isfix;colorcode;colorinfo;mainprofile;subcust;image;DATA1
```

MSC sütunları **başlık adıyla** okur; sütun adlarını değiştirmeyin. Ayırıcı olarak önce `;` denenir, dosya okunamazsa `,` denenir. Bir alan boşsa o sütunun yerini koruyun ve sonraki verileri sola kaydırmayın. Etiket ve sipariş bilgisi alanlarının hangilerinin kullanılacağı etiket düzenine bağlıdır.

| Alan | Açıklama |
|---|---|
| `id` | Parça kimliği; dosyanın sonuna kadar artan parça numarası. |
| `ksn` | Çubuk numarası. Aynı değerli satırlar aynı çubuktan kesilir. |
| `ksnbar` | Çubuk boyu. Son hane ondalıktır: `60000` = **6000,0 mm**. |
| `ktn` | Parçanın aynı çubuk içindeki sırası. |
| `ktnbar` | Kesilecek parça boyu. Son hane ondalıktır: `25000` = **2500,0 mm**. |
| `l` | Parçanın başlangıç kesim açısı (örnek: `45`). |
| `r` | Parçanın bitiş kesim açısı (örnek: `135`). |
| `code` | Parçanın profil / çubuk kodu. |
| `info` | Profil veya çubuk hakkında açıklama. |
| `width` | Pencere / çerçeve genişliği. |
| `height` | Pencere / çerçeve yüksekliği. |
| `trolley` | Parçanın konulacağı araba numarası. |
| `box` | Araba içindeki göz / kutu numarası. |
| `orientation` | Parçanın çerçevedeki konumu; örneğin üst, alt, sağ veya sol. |
| `reinf` | Destek sacı kodu. |
| `reinfbar` | Destek sacı boyu. |
| `pos` | Pencere / pozisyon numarası; aynı pencerenin parçaları aynı değeri alır. |
| `prono` | Üretim numarası. |
| `offno` | Sözleşme numarası. |
| `agent` | Bayi / dağıtıcı bilgisi. |
| `customer` | Müşteri bilgisi. |
| `date` | Tarih bilgisi; gösterim biçimini dosyayı hazırlayan sistemle birlikte kontrol edin. |
| `nccode` | **İşlem / makro bilgisi.** Bir veya birden fazla 12 karakterlik işlem bloğu; ayrıntısı aşağıda. |
| `isfix` | Örnek dosyada `0` yazılır. |
| `colorcode` | Renk kodu. |
| `colorinfo` | Renk açıklaması. |
| `mainprofile` | Ana profil / çubuk kodu. |
| `subcust` | İlave müşteri bilgisi. |
| `image` | Etikette basılacak görselin dosya yolu. |
| `DATA1` | Etikette basılabilecek ilave bilgi. |

Renk kodlarının anlamı bu rehberde ayrıntılı verilmez; renk tablosunu dosyayı hazırlayan sistemle birlikte kontrol edin.

## Çubuk ve parça sırası

| `id` | `ksn` | `ktn` | Anlamı |
|---:|---:|---:|---|
| 1 | 1 | 1 | Birinci çubuğun birinci parçası |
| 2 | 1 | 2 | Birinci çubuğun ikinci parçası |
| 3 | 2 | 1 | İkinci çubuğun birinci parçası |
| 4 | 2 | 2 | İkinci çubuğun ikinci parçası |

`id` dosya genelindeki parça numarasıdır. `ktn`, yeni bir çubuğa geçildiğinde o çubuk içindeki parça sırasını gösterir.

## Boy ve açı gösterimi

- `ksnbar = 60000` → **6000,0 mm** çubuk boyu.
- `ktnbar = 25000` → **2500,0 mm** parça boyu.
- `l = 45`, `r = 135` → başlangıç ve bitiş kesim açıları; tek sayı olarak yazılır.

Son hanenin ondalık olduğu kural `ksnbar` ve `ktnbar` için geçerlidir. `width`, `height` ve `reinfbar` alanlarına aynı ölçeği otomatik olarak uygulamayın; bu alanların ölçeğini dosyayı hazırlayan sistemle birlikte kontrol edin.

## `nccode` — işlem / makro alanı

Her işlem **12 karakterlik** bir bloktur. Aynı parçada birden fazla işlem varsa bloklar art arda yazılır.

```text
H | 52 | 01 | 01 | 03000
```

Dikey çizgiler yalnız açıklama içindir; gerçek alanda bulunmaz.

| Bölüm | Karakter sırası | Uzunluk | Açıklama |
|---|---|---:|---|
| `H` | 1 | 1 | Blok başlangıç karakteri |
| `52` | 2–3 | 2 | Tool kodu |
| `01` | 4–5 | 2 | Operasyon kodu |
| `01` | 6–7 | 2 | Aksesuar kodu |
| `03000` | 8–12 | 5 | İşlem konumu; son hane ondalıktır: **300,0 mm** |

Bu örneğin tam gösterimi:

```text
H52010103000
```

Baştaki sıfırları koruyun: Tool `52`, konum `3000` değil `03000` yazılır.

## SC224 tool kodları

| Tool | İşlem |
|---|---|
| `01`–`10` | Freze |
| `41`, `42` | Conta kertme |
| `43` | Parça başı orta kayıt kertme |
| `44` | Parça sonu orta kayıt kertme |
| `51` | Üçlü delme |
| `52` | Vidalama |
| `53` | Kasa montaj deliği |

Bu makinede **V kesim yoktur**; V kesim tool kodu (`20`) kullanılmaz.

### Örnekler

Freze, iki işlem:

```text
H01010105000H02010110000
```

Conta kertme (`41`) ve parça başı orta kayıt kertme (`43`):

```text
H41010100000H43010100000
```

Vidalama (`52`) ve üçlü delme (`51`):

```text
H52010103000H51010108000
```

Kasa montaj deliği (`53`):

```text
H53010105000
```

Her blok 12 karakterdir; bloklar `H` karakterinden ayrılır, bu yüzden blok içinde `H` kullanılmaz.

Bir blok 12 karakterden kısa veya sayısal olmayan karakter içeriyorsa MSC o parçanın **hiçbir işlemini** okuyamaz. Kesim boyları doğru olsa bile işlemler eksik kalır.

**Operasyon ve aksesuar kodları (`01` / `01`) ile konumlar yukarıdaki örneklerde temsilidir.** Bu kodlar her profil için evrensel bir işlem listesi değildir. İşlem kodunun makinedeki karşılığını [Makro Eşleştirme](macro_mapping_tr.md) ve profilin işlem tanımlarıyla birlikte kontrol edin.

## Temsili dosya

[30 sütunlu SC224 örnek CSV'sini indir](downloads/SC224_Job_Example.csv)

Örnekte müşteri, sipariş ve profil değerleri temsilidir. Ayırıcı `;` kullanılmıştır. Üretimden önce kendi makinenizin profil, işlem ve aktarım ayarlarıyla eşleştirin.

## Aktarımdan önce kontrol

1. Sütun başlıklarını ve satırlardaki alan sayısını örnek dosyayla karşılaştırın; boş alanlar sonraki sütunları kaydırmamalıdır.
2. Çubuk numarası, çubuk içi parça sırası, çubuk / parça boyları ve kesim açılarını kontrol edin.
3. Profil ve ana profil kodlarının makinede doğru tanımlarla eşleştiğini doğrulayın.
4. `nccode` bloklarının **12 karakter** olduğunu ve Tool kodunun **2 hane** yazıldığını kontrol edin; baştaki sıfırları koruyun.
5. Tool kodlarının SC224 tablosuna uyduğunu kontrol edin (`41`–`44` kertme, `51`–`53` delme / vidalama).
6. Aktarımdan sonra parça listesinde boyları ve işlem görünümünü kontrol edin.

[MSC ana sayfası](index.md) · [Makro Eşleştirme](macro_mapping_tr.md)
