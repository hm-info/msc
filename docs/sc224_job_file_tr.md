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
| `20` | Testere kesim (kesim istasyonu) |
| `41`, `42` | Conta kertme |
| `43` | Parça başı orta kayıt kertme |
| `44` | Parça sonu orta kayıt kertme |
| `51` | Üçlü delme |
| `52` | Vidalama |
| `53` | Kasa montaj deliği |

`20`–`29` aralığındaki Tool kodlu işlemler kesim istasyonunda (testere) yürütülür; `SUBS` klasöründeki testere kesim alt programları `D20` kullanır.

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

## Makro G kod alt programları

Makro işlemleri makinenin `CNC` klasöründeki G kod alt programlarıyla yapılır. Ana programlar `ProgMilling.nc` ve `ProgSaw.nc` yalnızca `R1` parametresinde verilen alt programı çağırır:

```text
L=R1
M30
```

| Klasör | İçerik |
|---|---|
| `CNC/SUBM` | Freze makroları (Tool 1–4, yani `D1`–`D4`) ve `Templates` alt klasörü |
| `CNC/SUBS` | Kesim (testere) alt programları (`D20`) |
| `CNC/SUBS_CuttingWithCylinder` | Kesim testere pistonu ile yapılacaksa kullanılan kesim alt programları |

### Dosya adı

`SUBM` dosyalarının adı `L` + araç numarası + operasyon kodu + aksesuar kodudur. Genel olarak dosyanın ikinci satırındaki araç seçimi (`D…`) adın ilk rakamıyla aynıdır.

| Dosya | Araç | Operasyon | Aksesuar |
|---|---|---|---|
| `L10101.nc` | `D1` | `01` | `01` |
| `L20101.nc` | `D2` | `01` | `01` |
| `L30101.nc` | `D3` | `01` | `01` |
| `L40101.nc` | `D4` | `01` | `01` |

`SUBM/Templates` klasöründe başlangıç noktası olarak kullanılabilecek şablonlar bulunur: `CIRCLE_0_DEGREE`, `CIRCLE_180_DEGREE`, `DRAINAGE_45_DEGREE`, `HOLE_0_DEGREE`, `HOLE_180_DEGREE`, `RECTANGLE_180_DEGREE`, `TRIPLE_CIRCLE_180_DEGREE`.

### R parametreleri

Alt programların başında şu parametreler tanımlıdır. `R1`–`R8` dosyada değer almaz, yorum satırı olarak listelenir ve makro çağrılırken dışarıdan verilir; `R9` ve şekil parametreleri (`R10` ve sonrası) dosyada sabit değerle atanır.

| Parametre | Açıklama |
|---|---|
| `R1` | Alt G kod adı |
| `R3` | Tool yarıçapı |
| `R5` / `R6` / `R7` | Makro X / Y / Z başlangıç pozisyonu |
| `R8` | Makro açısı (`Q1`, C ekseni) |
| `R9` | Toplam makro uzunluğu (X ekseninde) |
| `R80` | `1` ise R parametreleri okunduktan sonra koddan çıkılır |

Her şekil için sekiz parametrelik bir blok vardır. Birinci şekil `R10`–`R18`, ikinci şekil `R20`–`R28`, üçüncü şekil `R30`–`R38` kullanır. Aşağıda `X` şekil numarasıdır; örneğin `R10` birinci şeklin işlem uzunluğudur.

| Parametre | Açıklama |
|---|---|
| `RX0` | İşlem uzunluğu (kanal boyu) |
| `RX1` | İşlem yüksekliği / genişliği |
| `RX2` | İşlem çapı (daire ise) |
| `RX3` | İşlem derinliği |
| `RX5` | X başlangıç pozisyonu (1. şekil hariç) |
| `RX7` | İşlem hızı, hızlı |
| `RX8` | İşlem hızı, yavaş |

Dosyalardaki `@122 R80 K1 K5000` satırı, `R80 = 1` olduğunda programı `N5000` satırına (`M17`, alt programın sonu) atlatır; makine bu şekilde yalnızca parametreleri okutur. Konumlama `G00 G90 Q1=R8`, `X=R5 Z=R7`, `Y=R6` ile yapılır. `M15` freze C ekseni Zimmer frenini aktif eder (arka kanalda RC1, ön kanalda RC2).

### Örnek 1 — tek şekilli düz dalma (`L10101`)

Tek şekil, `D1`. İşlem uzunluğu 30, derinlik 10; Y ekseni derinlik kadar dalıp geri çıkar:

```text
L10101
D1
(R1             (Sub G code name)
(R3         (Tool radius)
(R5         (Macro X begin position)
(R6         (Macro Y begin position)
(R7         (Macro Z begin position)
(R8         (Macro angle)
(R80            (Quit g code after assigned R Parameters)
R9=30           (Total macro X length)
(-----------------------------------------------)
(----------------- PARAMTERES ------------------)
(------------------- Shape 1 -------------------)
R10=30      (Operation length)
R11=0       (Operation heigth)
R12=0           (Operation diameter)
R13=10      (Operation depth)
R15=0           (X begin pos)
R17=1000        (Operation speed -high)
R18=300     (Operation speed -low)
@122 R80 K1 K5000
(-----------------------------------------------)
(------------------- G CODES -------------------)
N0010 G00 G90 Q1=R8
N0015 M15
N0020 G00 G90 X=R5 Z=R7
N0030 G00 G90 Y=R6
(-----------------------------------------------)
(------------------- Shape 1 -------------------)
N0050 G01 G91 F=R17 y=R13
N0060 G01 G91 F=R17 y=-R13
N0070 G00 G90 Y=R6
(-----------------------------------------------)
N5000 M17
```

### Örnek 2 — dikdörtgen cep (`L40101`)

`D4`, işlem uzunluğu 105, yüksekliği 18, derinliği 27. Z derinliğe iner, X/Y ile dikdörtgen çizilir, Z geri çıkar:

```text
L40101
D4
(R1             (Sub G code name)
(R3         (Tool radius)
(R5         (Macro X begin position)
(R6         (Macro Y begin position)
(R7         (Macro Z begin position)
(R8         (Macro angle)
(R80            (Quit g code after assigned R Parameters)
R9=105      (Total macro X length)
(-----------------------------------------------)
(----------------- PARAMTERES ------------------)
(------------------- Shape 1 -------------------)
R10=105     (Operation length)
R11=18      (Operation heigth)
R12=0           (Operation diameter)
R13=27      (Operation depth)
R15=0           (X begin pos)
R17=1000        (Operation speed -high)
R18=700     (Operation speed -low)
@122 R80 K1 K5000
(-----------------------------------------------)
(------------------- G CODES -------------------)
N0010 G00 G90 Q1=R8
N0020 G00 G90 X=R5+R3 Y=R6 Z=R7
 (-----------------------------------------------)
 (------------------- Shape 1 -------------------)

N0050 G01 G91 Z=R13 F=R17
N0070 G01 G91 Y=R11/2-R3
N0075 G01 G91 X=R10-R3-R3 F=R18
N0080 G01 G91 Y=-R11+R3+R3
N0085 G01 G91 X=-R10+R3+R3
N0110 G01 G91 Y=R11/2-R3
N0130 G00 G91 Z=-R13
(-----------------------------------------------)
N5000 M17
```

### Örnek 3 — üç daire, çok şekilli (`L30101`)

`D3`. Üç şeklin her biri çap 10, derinlik 35; ikinci ve üçüncü şeklin X başlangıcı 21,2'dir. Aşağıda yalnızca birinci şekil gösterilmiştir:

```text
L30101
D3
(R1             (Sub G code name)
(R3         (Tool radius)
(R5         (Macro X begin position)
(R6         (Macro Y begin position)
(R7         (Macro Z begin position)
(R8         (Macro angle)
(R80            (Quit g code after assigned R Parameters)
R9=53.5         (Total macro X length)
(-----------------------------------------------)
(----------------- PARAMTERES ------------------)
(------------------- Shape 1 -------------------)
R10=0           (Operation length)
R11=0       (Operation heigth)
R12=10      (Operation diameter)
R13=35      (Operation depth)
R15=0           (X begin pos)
R17=2500        (Operation speed -high)
R18=300     (Operation speed -low)
    ...  (Shape 2 ve Shape 3 aynı yapıda; R20–R28 ve R30–R38)
@122 R80 K1 K5000
(-----------------------------------------------)
(------------------- G CODES -------------------)
N0010 G00 G90 Q1=R8
N0020 G00 G90 X=R5+R3 Y=R6 Z=R7
(-----------------------------------------------)
(------------------- Shape 1 -------------------)
N0030 G00 G91 X=R12/2-R3
N0040 G01 G91 F=R17 Y=R13
N0050 G18 G03 F=R18
N0060 X=R12/2-R3 U=R12/2-R3
N0070 I=-R12/2+R3
N0080 G00 G91 X=-R12/2+R3
N0090 G00 G91 Y=-R13
    ...  (Shape 2 ve Shape 3 aynı yapıda; R20–R28 ve R30–R38)
```

### Testere kesim alt programları (`SUBS`)

`SUBS` klasöründeki alt programlar testere ile kesim yapar ve `D20` ile çalışır. Y ekseni kesim konumu (`R19`), zemin konumu (`R20`), C ekseni açısı (`R8`) ve hız (`R17`) ile tanımlanır. Dosya adı aynı kuralla `L` + araç + operasyon + aksesuar biçimindedir, ancak altı hanelidir (`L200801`).

Kesimi M komutları yürütür. PLC'deki karşılıkları:

| Komut | PLC'de yaptığı |
|---|---|
| `M71` | Testere motorunu çalıştırır ve keser |
| `M81` | Testere geri döner |
| `M77` | Baskıları basar |
| `M87` | Baskıları bırakır, profili / tutucuyu geri çeker |
| `M15` | Freze C ekseni Zimmer frenini aktif eder (arka kanalda RC1, ön kanalda RC2) |
| `M17` | Alt programın sonu; PLC yalnızca onaylar |

`M70` ve `M80` bazı `SUBS` dosyalarında geçer, ancak bu makinenin PLC yazılımında bu kodlar için ayrı bir işlem yoktur.

Tek kesim (`L200801`): testere kesim konumuna iner (`M71`), kesim yapılır, geri döner (`M81`) ve zemin konumuna gider:

```text
L200801
R19=150         (Y Cut Pos)
R20=-26         (Y Ground Pos)
(R17=500        (Operation speed -high)

N0010 D20
N0020 G0 G90 Q1=R8
N0030 M71
N0040 G01 G90 F=R17 Y=R19
N0050 G00 G90 Y=R20
N0060 M81
N0070 M17
```

İki kesim, baskılarla (`L200701`): ilk kesimden sonra baskılar bırakılıp tutucu geri alınır (`M87`), C ekseni 135° olur, X ekseni `-R5` kadar kayar, baskılar basılır (`M77`) ve ikinci kesim yapılır:

```text
L200701
D20
(R1             (Sub G code name)
(R3         (Tool radius)
(R5         (Macro X begin position)
(R6         (Macro Y begin position)
(R7         (Macro Z begin position)
(R8         (Macro angle)
(R17            (Operation speed -high)
(R80            (Quit g code after assigned R Parameters)
(Q1:            (C Axis)
(Y :            (Y1 Axis)
(R9=0           (Total macro X length)
(-----------------------------------------------)
(----------------- PARAMTERES ------------------)
(------------------- Shape 1 -------------------)
R10=0           (Operation length)
R11=0           (Operation heigth)
R12=0           (Operation diameter)
R13=10          (Operation depth)
R15=0           (X begin pos)
R18=500         (Operation speed -low)
R19=150         (Y Cut Pos)
R20=-40         (Y Ground Pos)
@122 R80 K1 K5000
(-----------------------------------------------)
(------------------- G CODES -------------------)
N0010 G00 G90 Q1=R8 X
(-----------------------------------------------)
N0020 M71
N0030 G01 G90 F=R17 Y=R19
N0040 M81
N0050 G00 G90 Y=R20
N0060 M87       (BASKILARI BIRAK VE TUTUCU GRIPPER GERI)
N0070 G00 G90 Q1=135 G91 X=-R5  (C 135 X KESIM POZ)
N0080 M77       (BASKILARI BAS)
N0090 M71
N0100 G01 G90 F=R17 Y=R19
N0110 M81
N0120 G00 G90 Y=R20
(-----------------------------------------------)
N5000 M17
```

Bu örnekler makinenin G kod klasörlerinden alınmıştır. Parametre değerleri (`R10`–`R20`, hızlar, derinlikler) profile ve makineye göre değişir; üretimde kendi makinenizin G kodlarını esas alın.

## Temsili dosya

[30 sütunlu SC224 örnek CSV'sini indir](downloads/SC224_Job_Example.csv)

Örnekte müşteri, sipariş ve profil değerleri temsilidir. Ayırıcı `;` kullanılmıştır. Üretimden önce kendi makinenizin profil, işlem ve aktarım ayarlarıyla eşleştirin.

## Aktarımdan önce kontrol

1. Sütun başlıklarını ve satırlardaki alan sayısını örnek dosyayla karşılaştırın; boş alanlar sonraki sütunları kaydırmamalıdır.
2. Çubuk numarası, çubuk içi parça sırası, çubuk / parça boyları ve kesim açılarını kontrol edin.
3. Profil ve ana profil kodlarının makinede doğru tanımlarla eşleştiğini doğrulayın.
4. `nccode` bloklarının **12 karakter** olduğunu ve Tool kodunun **2 hane** yazıldığını kontrol edin; baştaki sıfırları koruyun.
5. Tool kodlarının SC224 tablosuna uyduğunu kontrol edin (`20` kesim, `41`–`44` kertme, `51`–`53` delme / vidalama).
6. Aktarımdan sonra parça listesinde boyları ve işlem görünümünü kontrol edin.

[MSC ana sayfası](index.md) · [Makro Eşleştirme](macro_mapping_tr.md)
