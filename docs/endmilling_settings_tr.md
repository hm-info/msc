---
title: MSC — Kertme Ayarları
lang: tr
pdf: msc-endmilling-settings-tr.pdf
---

# Kertme Ayarları

<div class="document-tools" markdown="1">
[English](endmilling_settings_en.md) · **[PDF indir](downloads/msc-endmilling-settings-tr.pdf)**
</div>

## PLC

**I.** Kertme ekseni yani `1K1` home yapılı bir eksendir.

Derleme seçenekleri için bkz. PLC devreye alma (sayfanın sonu).

## MSC

**I.** Kertme Pozisyonlaması için gerekli parametreler ayarlanmalıdır.  

  _(* Parametreler → Kesim İst. *)_
  
- `stKaliciData.PosLmtMin_1K1`
- `stKaliciData.PosLmtMax_1K1`
  - _(* 1K1 limitler kalıcıdatadan değişir, TSM programından limitler değiştirilemez. *)_
  - _(* Maks. limit pozisyonu Kertme İleri Sensörü görmeyecek şekilde ayarlanmalıdır. *)_
- `stKaliciData.fKertmeOffset`
  - _(* Profilin kertme pozisyonuna gelmesi için kullanılan offset değeri *)_
- `stKaliciData.fKertmeCenterPosition`
  - _(* Kertme bıçağının tablanın sıfır noktasından geçtiği pozisyon *)_
- `stKaliciData.fKertmeProfilGenislik`
  - _(* Kertme yapılacak profillerdeki maks. genişlik ölçüsü *)_
- `stKaliciData.fKertmeBicakCap`
  - _(* Kertmedeki büyük bıçağın çap ölçüsü *)_
  - _(* Revolverli makinede kademe 11–26 ile çalışırken bu değer PLC tarafından kademenin bıçak çapıyla değiştirilir; bkz. Revolverli Makine *)_
- `stKaliciData.fKertmeTolerans`
  - _(* Kertme işleminden sonra bıçağın profilden kurtulma değeri *)_
- `stKaliciData.fKertmeMaxVelocity`
- `stKaliciData.fKertmeMidVelocity`
- `stKaliciData.fKertmeSlowVelocity`

**II.** `Tool23` ve `Tool24` takım sayfasında yok ise database eklenir. _(* Master → DBMaster.mdb *)_

![image001](_media/endmilling/image001.png)

**III.** Profil tanımlarında istenilen profil için **Kertme** kutusu ve **Kertme Kademesi** ayarlanır. Kademe değerleri: revolversiz makinede 1 (üst bıçak) veya 2 (alt bıçak); revolverli makinede 11–16 veya 21–26 _(* bkz. Revolverli Makine *)_.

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

Kertme tablasında revolver bulunan makinede bıçak seçimi kademe numarasıyla yapılır ve her kademe için ayrı bıçak çapı girilir.

### Kademe numarası ne demek? (örnek: 11)

Kademe numarası iki yerde geçer.

1. **Profil tanımında yazılır** (Profiller ve Makrolar → Profil Tanımları, "Kertme Kademesi" sütunu). O profil için hangi bıçağın ve hangi revolver konumunun kullanılacağını söyler. Onlar basamağı bıçağı belirler: 1 = üst bıçak, 2 = alt bıçak. Birler basamağı revolver konumudur (1–6). Yani 11 = üst bıçak, revolver 1. konum; 21 = alt bıçak, revolver 1. konum; 13 = üst bıçak, revolver 3. konum.
2. **Parametrelerde karşılığı vardır** (Parametreler → 08_NOTCHING, örneğin "Kertme üst bıçak çapı - kademe 11 (mm)" satırı; `stKaliciData.fKertmeBicakGenislik[11]`). O konumdaki bıçağın çapı buraya girilir; makine kertme konumunu bu çaptan hesaplar.

Örnek: profilde kademe 11 seçili ve "kademe 11" satırında 70 yazıyorsa, makine parça sonu kertmesinden önce revolveri 1. konuma çevirir, üst bıçağı kullanır ve bıçak çapını 70 mm alır.

| Kademe | Bıçak | Revolver konumu | Çapın girildiği satır |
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

1. **Parametreler > 08_NOTCHING** sayfasında kullanılacak her kademenin **Kertme üst bıçak çapı - kademe N (mm)** (kademe 11–16) veya **Kertme alt bıçak çapı - kademe N (mm)** (kademe 21–26) satırına o konumdaki bıçağın ölçülen gerçek çapını mm olarak yazın. Artı bir değer girin (örneğin 70 veya 140). Bu bir ofset ya da ince ayar değeri değildir. Kullanılmayacak kademe 0 kalabilir.
2. **Profil Tanımları** sayfasında profil için **Kertme** kutusunu ve **Kertme Kademesi**'ni ayarlayın (aşağıya bakın).
3. Deneme kesimi yapın; kertme konumunu ve revolverin döndüğü konumu kontrol edin.
4. Profilin **Kertme Kademesi** en son onaylanan kademeden farklıysa besleme sırasında uyarı 6333 çıkar; makine bekler ve Start lambası yanıp söner. Profilde tanımlı kademeye uygun bıçağın takılı olduğunu kontrol edin (gerekirse bıçağı değiştirin), sonra **Start** butonuna 3 saniye basılı tutun. Uyarı kalkar, makine devam eder ve bu kademeyi hatırlar. Makine yeniden açıldıktan sonra kademeli ilk profilde de uyarı bir kez çıkar; aynı şekilde onaylayın.

**Kertme kutusu ve Kertme Kademesi (Profil Tanımları):**

- Profilin her parçasının iki ucunda da kertme yapılacaksa **Kertme** kutusunu işaretleyin. Bu durumda **Kertme Kademesi** girilmelidir (0 olamaz).
- **Kertme** kutusu işaretli değilse kertme yalnız iş dosyasında takım 23 (parça başı, `H043`) veya takım 24 (parça sonu, `H044`) kullanılan yerde yapılır. **Kertme Kademesi** bu işlemlerde de bıçağı seçer; bu yüzden kutu işaretli olmasa bile girilmelidir.

> **Uyarı:** Çap değeri 0 ya da eksi (örneğin -2) olan kademe satırda bırakılmamalı ve hiçbir profile yazılmamalıdır. Makine girilen değeri olduğu gibi kullanır ve denetlemez; bıçak çapı kertme konumunun ve bıçak yolunun hesabında kullanılır, bu yüzden yanlış değer kertmeyi yanlış yere veya derinliğe taşır ve çarpma riski oluşur. Revolverli makinede ayrı bir kertme ofseti yoktur; kertme konumu yanlışsa önce girilen çapı gerçek bıçakla karşılaştırın.

### Revolver nasıl çalışır

- Revolver, kesim tablasında 6 konumlu bir dayamadır (kademeli cıvata dizisi). Her konum bir kertme bıçağına karşılık gelir.
- Revolver yalnız **parça sonu** kertmede önemlidir. Tabla, seçili revolver cıvatası üzerinden ön pime dayanarak durur. Revolverli makinede ön pim kullanılır, arka pim iptaldir.
- **Parça başı** kertmede tabla tam açılır; revolver cıvatası hiçbir pime dayanmaz, revolver kullanılmaz.
- Parça sonu kertmede PLC, kertmeden önce revolveri kademenin konumuna çevirir ve revolverin konuma ulaşmasını bekler. Revolver hedef konuma ulaşamazsa alarm 6127 verir.

### Ayarlar

Revolverli makinede (PLC derleme seçeneği için bkz. PLC devreye alma):

- Kertmede ön pim kullanılır; arka pim iptaldir (arka pim valf kontrolü ve arka pim piston alarmları devre dışıdır).
- Kertme ofseti olarak `stKaliciData.fKertmeOffset` yerine bıçak çapı kullanılır.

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

_(* PLC → GV_Definitons.exp *)_

- `C_OPTION_END_MILLING` (* Makinede kertme opsiyonu *)
- `C_REVERSE_ENDMILLING` (* Kertme bıçağı ters *)
- `C_ENDMILLING_BLADE_COMPRESS_SENSOR` (* Kertme bıçak sıkıştırma sensor opsiyonu *)
- `C_CUT_TABLE_REVOLVER_INSTALLED` (* Kertme revolver opsiyonu; standartta kapalıdır, yalnız revolverli makinede açılır *)
