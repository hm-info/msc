---
title: MSC — Kertme Ayarları (NR241 / NR242)
lang: tr
pdf: msc-endmilling-settings-tr.pdf
---

# Kertme Ayarları (NR241 / NR242)

<div class="document-tools" markdown="1">
[English](endmilling_settings_en.md) · **[PDF indir](downloads/msc-endmilling-settings-tr.pdf)**
</div>

> Bu sayfa **NR241 ve NR242** içindir. SC220-80 kertme ayarları için [SC220-80 kertme kalibrasyonu](https://hm-info.github.io/sc220-80/endmilling_calibration_tr.html) sayfasına bakın.

## PLC

**I.** Kertme ekseni yani `1K1` home yapılı bir eksendir.

Derleme seçenekleri için bkz. PLC devreye alma (sayfanın sonu).

## MSC

**I.** Kertme konumlaması **Parametreler → 08_NOTCHING** sayfasından ayarlanır. Ayarlanan satırlar bunlardır.

- `stKaliciData.PosLmtMin_1K1` — 1K1 ekseni minimum limit pozisyonu (mm)
- `stKaliciData.PosLmtMax_1K1` — 1K1 ekseni maksimum limit pozisyonu (mm)
  - _(* 1K1 yazılım limitleri bu satırlardan gelir. *)_
  - _(* Bıçak ileri sensörü, eksen minimum limite giderken beklenir. Maksimum limit karşı uçtur. *)_
- `stKaliciData.KertmeEkseniHomePoz` — Kertme ekseni home pozisyonu (mm)
- `stKaliciData.KertmeBicakKilitPoz` — Kertme ekseni park ve bıçak kilit pozisyonu (mm)
  - _(* Kertme bitince bıçak bu konuma park eder. *)_
- `stKaliciData.fKertmeOffset` — Kertme tool X offset değeri (mm)
  - _(* Revolversiz makinede profilin X kaymasıdır: kesim konumuna bu değer eklenir. *)_
  - _(* Revolverli makinede bu satır kullanılmaz. X kayması, seçilen kademenin bıçak çapıdır; bkz. Revolverli Makine. *)_
- `stKaliciData.fKertmeBicakGenislik[11]` … `[16]` ve `[21]` … `[26]` — Kertme üst/alt bıçak çapı - kademe N (mm)
  - _(* Ekran adı çaptır. Revolverli makinede bu satır kertme yerinin ince ayarıdır; ölçülen bıçak çapı (70, 140 gibi) yazılmaz. *)_
  - _(* Sayının kendisi kesim konumuna eklenir. 70 veya 140 yazılırsa profil o kadar kayar ve parça başı kertme yanlış yerde yapılır. *)_
  - _(* Sayının yarısı 1K1 yavaşlama noktasına eklenir. Üstüne sabit 10 mm vardır. −2 yazılırsa yavaşlama profil genişliği + 9 mm'de kalır: bıçak profile maksimum hızla dalar ve profilden çıkmadan hızlı hıza geçer. Kertme öncesi X0 geri çekilmesi kesim konumu + 49 mm olur. *)_
  - _(* 0, X kaymasını atlar. Kullanılmayacak kademe 0 kalır ve profile yazılmaz. *)_
- `stKaliciData.fKertmeMaxVelocity` — Parça Başı Kertme Maksimum Hız (mm/s)
  - _(* K1 hızlı hızı. Parça başı ve parça sonu kertmede kullanılır. *)_
- `stKaliciData.fKertmeSlowVelocity` — Parça Başı Kertme Yavaş Hız (mm/s)
  - _(* K1 kesim hızı. Parça başı ve parça sonu kertmede kullanılır. *)_

Ekranda ayrı satır yoktur, ayarlanmaz: orta hız (`fKertmeMidVelocity`), kertme merkez pozisyonu (`fKertmeCenterPosition`), kertme toleransı (`fKertmeTolerans`), profil genişliği (`fKertmeProfilGenislik`). `fKertmeTolerans` 1K1 hesabına girmez; yavaşlama payı sabit 10 mm'dir. Tek bir `fKertmeBicakCap` satırı da yoktur; içteki çap bu kademe satırından dolar ve aynı sayı X kayması olur.

**II.** `Tool23` ve `Tool24` takım sayfasında yok ise database eklenir. _(* Master → DBMaster.mdb *)_

![image001](_media/endmilling/image001.png)

**III.** Profil tanımlarında istenilen profil için **Kertme** kutusu ve **Kertme Kademesi** ayarlanır. Kademe değerleri: revolversiz makinede 1 (üst bıçak) veya 2 (alt bıçak); revolverli makinede 11–16 veya 21–26 _(* bkz. Revolverli Makine *)_.

_(* SC220-80'de aynı sütun (ProfT6) Finn Offset'tir, kertme kademesi değildir; bkz. [Profil Tanımları](profile_definitions_tr.md). *)_

![image003](_media/endmilling/image003.png)
_(* Profiller ve Makrolar → Profil Tanımları *)_

**IV.** Kertme makroları tanımlanır. Parça başı için `Tool23`; parça sonu için `Tool24` seçilir.

![image005](_media/endmilling/image005.png)
_(* Profiller ve Makrolar → Makro Tanımları *)_

**V.** Kertme yapılacak profile işlenilecek kertme makroları tanımlanır.

![image007](_media/endmilling/image007.png)
_(* Profiller ve Makrolar → Profil-Makro Tanımları *)_

**VI.** İş dosyasında parça başı için `H043` parça sonu için `H044` kullanılmalıdır.

![image009](_media/endmilling/image009.png)

## Revolverli Makine

Kertme tablasında revolver bulunan makinede bıçak seçimi kademe numarasıyla yapılır ve her kademe için ayrı bir değer girilir.

### Kademe numarası ne demek? (örnek: 11)

Kademe numarası iki yerde geçer.

1. **Profil tanımında yazılır** (Profiller ve Makrolar → Profil Tanımları, "Kertme Kademesi" sütunu). O profil için hangi bıçağın ve hangi revolver konumunun kullanılacağını söyler. Onlar basamağı bıçağı belirler: 1 = üst bıçak, 2 = alt bıçak. Birler basamağı revolver konumudur (1–6). Yani 11 = üst bıçak, revolver 1. konum; 21 = alt bıçak, revolver 1. konum; 13 = üst bıçak, revolver 3. konum.
2. **Parametrelerde karşılığı vardır** (Parametreler → 08_NOTCHING, örneğin "Kertme üst bıçak çapı - kademe 11 (mm)" satırı; `stKaliciData.fKertmeBicakGenislik[11]`). Satıra ölçülen çap değil, kertme yerinin ince ayarı yazılır (birkaç mm, eksi olabilir). Sayının kendisi profilin X kaymasıdır. "Kertme tool X offset değeri" satırı revolverde kullanılmaz. Sayının yarısı 1K1 yavaşlama noktasına eklenir; sabit pay 10 mm'dir.

Örnek: profilde kademe 11 ve satırda −2 ise parça sonu kertmesinden önce revolver 1. konuma döner, üst bıçak kullanılır, profil kesim konumundan 2 mm kayar. Yavaşlama noktası profil genişliği + 9 mm'dir. Aynı satıra 70 yazılırsa profil 70 mm kayar.

| Kademe | Bıçak | Revolver konumu | Değerin girildiği satır |
| ------ | ----- | --------------- | --------------------- |
| 11 | Üst | Konum 1 | _Kertme üst bıçak çapı - kademe 11 (mm)_ |
| 12 | Üst | Konum 2 | _Kertme üst bıçak çapı - kademe 12 (mm)_ |
| 13 | Üst | Konum 3 | _Kertme üst bıçak çapı - kademe 13 (mm)_ |
| 14 | Üst | Konum 4 | _Kertme üst bıçak çapı - kademe 14 (mm)_ |
| 15 | Üst | Konum 5 | _Kertme üst bıçak çapı - kademe 15 (mm)_ |
| 16 | Üst | Konum 6 | _Kertme üst bıçak çapı - kademe 16 (mm)_ |
| 21 | Alt | Konum 1 | _Kertme alt bıçak çapı - kademe 21 (mm)_ |
| 22 | Alt | Konum 2 | _Kertme alt bıçak çapı - kademe 22 (mm)_ |
| 23 | Alt | Konum 3 | _Kertme alt bıçak çapı - kademe 23 (mm)_ |
| 24 | Alt | Konum 4 | _Kertme alt bıçak çapı - kademe 24 (mm)_ |
| 25 | Alt | Konum 5 | _Kertme alt bıçak çapı - kademe 25 (mm)_ |
| 26 | Alt | Konum 6 | _Kertme alt bıçak çapı - kademe 26 (mm)_ |

Revolver konum numarası 1–6 ile bıçakların fiziksel sırası makinede kontrol edilir.

### Servis için adımlar

1. **Parametreler > 08_NOTCHING** sayfasında kullanılacak her kademenin **Kertme üst bıçak çapı - kademe N (mm)** (kademe 11–16) veya **Kertme alt bıçak çapı - kademe N (mm)** (kademe 21–26) satırına ölçülen çapı değil, kertme yerinin ince ayarını yazın (birkaç mm, eksi olabilir). 70 veya 140 gibi bir çap profili o kadar kaydırır. Kullanılmayacak kademe 0 kalır ve profile yazılmaz.
2. **Profil Tanımları** sayfasında profil için **Kertme** kutusunu ve **Kertme Kademesi**'ni ayarlayın (aşağıya bakın).
3. Deneme kesimi yapın; kertme konumunu ve revolverin döndüğü konumu kontrol edin.
4. Profilin **Kertme Kademesi** en son onaylanan kademeden farklıysa besleme sırasında uyarı 6333 çıkar; makine bekler ve Start lambası yanıp söner. Profilde tanımlı kademeye uygun bıçağın takılı olduğunu kontrol edin (gerekirse bıçağı değiştirin), sonra **Start** butonuna 3 saniye basılı tutun. Uyarı kalkar, makine devam eder ve bu kademeyi hatırlar. Makine yeniden açıldıktan sonra kademeli ilk profilde de uyarı bir kez çıkar; aynı şekilde onaylayın.

**Kertme kutusu ve Kertme Kademesi (Profil Tanımları):**

- Profilin her parçasının iki ucunda da kertme yapılacaksa **Kertme** kutusunu işaretleyin. Bu durumda **Kertme Kademesi** girilmelidir (0 olamaz).
- **Kertme** kutusu işaretli değilse kertme yalnız iş dosyasında takım 23 (parça başı, `H043`) veya takım 24 (parça sonu, `H044`) kullanılan yerde yapılır. **Kertme Kademesi** bu işlemlerde de bıçağı seçer; bu yüzden kutu işaretli olmasa bile girilmelidir.

> **Uyarı:** Ekran adı çaptır; revolverli makinede satır X kaymasıdır. Ölçülen çap yazılmaz, ince ayar yazılır. 0 olan kademe profile yazılmaz. Değer değişince ilk kertme düşük hızda ve gözle kontrol edilir: sayının yarısı 1K1 yavaşlama noktasını da kaydırır, sabit pay 10 mm'dir.

### Revolver nasıl çalışır

- Revolver, kesim tablasında 6 konumlu bir dayamadır (kademeli cıvata dizisi). Üst ve alt iki ayrı bıçaktır. Birler basamağı dayama konumudur (1–6), ayrı bir bıçak değildir. 11 ve 21 ikisi de konum 1'dir: biri üst bıçak, biri alt bıçak.
- Revolver yalnız **parça sonu** kertmede önemlidir. Tabla, seçili revolver cıvatası üzerinden ön pime dayanarak durur. Revolverli makinede ön pim kullanılır, arka pim iptaldir.
- **Parça başı** kertmede tabla tam açılır; revolver cıvatası hiçbir pime dayanmaz, revolver kullanılmaz.
- Parça sonu kertmede PLC, kertmeden önce revolveri kademenin konumuna çevirir ve revolverin konuma ulaşmasını bekler. Revolver hedef konuma ulaşamazsa alarm 6127 verir.

### Ayarlar

Revolverli makinede (PLC derleme seçeneği için bkz. PLC devreye alma):

- Kertmede ön pim kullanılır; arka pim iptaldir (arka pim valf kontrolü ve arka pim piston alarmları devre dışıdır).
- Kertme tool X offset değeri (`stKaliciData.fKertmeOffset`) revolverde kullanılmaz. Kademe satırındaki sayının kendisi profilin X kayması, yarısı 1K1 yavaşlama payıdır. Sabit ek pay 10 mm'dir. Ölçülen bıçak çapı bu satıra yazılmaz.

**I.** Kademe kuralları:

- Revolverli makinede kademe yukarıdaki tablodaki değerlerden biri olmalıdır; başka değerler (1, 2, 17, 27 vb.) geçersizdir.
- **Kertme** kutusu işaretli bir profilde kademe 0 olamaz (alarm 6083).
- **Kertme** kutusu işaretli olmasa bile takım 23 / 24 (`H043` / `H044`) ile uç kertme yapılan profilde kademe girilmelidir. Revolverli makinede kademe 0 bırakılırsa iş sırasında alarm 6087 / 6088 verir.

**II.** İlgili alarmlar:

| Alarm | Metin                                                  | Anlamı                                                                                  |
| ----- | ------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| 6083  | Kertme Kademesi Hatalı Konum Tanımlanmış !             | İş başında kademe geçersiz. Profil tanımlarında kademeyi düzeltip işi baştan başlatın.   |
| 6087  | Parça Başı Kertme Yapılırken Hata Oluştu !             | Parça başı kertmede hata. Revolverli makinede geçersiz kademe de bu alarmı verir; kademeyi kontrol edip işi baştan verin. |
| 6088  | Parça Sonu Kertme Yapılırken Hata Oluştu !             | Parça sonu kertmede hata. Revolverli makinede geçersiz kademe de bu alarmı verir; kademeyi kontrol edip işi baştan verin. |
| 6127  | Tabla Konum Revolveri Hedef Pozisyona Ulaşamadı !      | Revolver hedef konuma gelmedi. İlgili sensörü veya hava beslemesini kontrol edin.         |
| 6333  | Makinede Takılı Olan Kertme Bıçağı Profilde Tanımlanan İle Uyumsuz ! | Besleme sırasında profilin kertme kademesi en son onaylanan kademeden farklı. Makine bekler, Start lambası yanıp söner. Profildeki kademeye uygun bıçağın takılı olduğunu kontrol edin (gerekirse bıçağı değiştirin), sonra Start butonuna 3 saniye basılı tutun; uyarı kalkar ve makine devam eder. |

## PLC devreye alma (mühendis için)

**I.** Gerekli opsiyonlar aktif edilir.

_(* PLC → GV_DEFINITIONS.EXP *)_

- `C_OPTION_END_MILLING` (* Makinede kertme opsiyonu *)
- `C_REVERSE_ENDMILLING` (* Kertme bıçağı ters *)
- `C_ENDMILLING_BLADE_COMPRESS_SENSOR` (* Kertme bıçak sıkıştırma sensor opsiyonu *)
- `C_CUT_TABLE_REVOLVER_INSTALLED` (* Kertme revolver opsiyonu; standartta kapalıdır, yalnız revolverli makinede açılır *)
