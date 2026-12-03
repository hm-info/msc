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

**II.** Gerekli opsiyonlar aktif edilir.

_(* PLC → GV_Definitons.exp *)_

- `C_OPTION_END_MILLING` (* Makinede kertme opsiyonu *)
- `C_REVERSE_ENDMILLING` (* Kertme bıçağı ters *)
- `C_ENDMILLING_BLADE_COMPRESS_SENSOR` (* Kertme bıçak sıkıştırma sensor opsiyonu *)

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

**III.** Profil tanımlarında istenilen profil için **kertme sütunu** ve **kertme kademesi** seçilir. Kademe değerleri: revolversiz makinede 1 (üst bıçak) veya 2 (alt bıçak); revolverli makinede 11–16 veya 21–26 _(* bkz. Revolverli Makine *)_.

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

### Servis için adımlar

1. **Parametreler → 08_NOTCHING** sayfasında her kademenin bıçak çapı satırına (_Kertme üst bıçak çapı - kademe N (mm)_ veya _Kertme alt bıçak çapı - kademe N (mm)_; `stKaliciData.fKertmeBicakGenislik[N]`) o konumdaki bıçağın gerçek çapını yazın. Kullanılmayacak kademe 0 kalabilir.
2. **Profiller ve Makrolar → Profil Tanımları** sayfasında profil için **kertme sütununu** ve **kertme kademesini** seçin (üst bıçak 11–16, alt bıçak 21–26).
3. Deneme kesimi yapın; kertme konumunu ve revolverin döndüğü konumu kontrol edin.

Örnek: üst bıçağın çapı 70 mm ve bıçak revolver konumu 1'de ise _Kertme üst bıçak çapı - kademe 11 (mm)_ satırına 70 yazılır; profilde kertme kademesi 11 seçilir.

Revolver konum numarası 1–6 ile bıçakların fiziksel sırası makinede kontrol edilir.

> **Uyarı:** Çap değeri 0 olan kademe hiçbir profile yazılmamalıdır. PLC bu kademede bıçak çapını 0 alır; kertme konumu yarıçap kadar yanlış hesaplanır, kertme yanlış yerde veya derinlikte yapılır ve çarpma riski oluşur.

### Revolver nasıl çalışır

- Revolver, kesim tablasında 6 konumlu bir dayamadır (kademeli cıvata dizisi). Her konum bir kertme bıçağına karşılık gelir.
- Revolver yalnız **parça sonu** kertmede önemlidir. Tabla, seçili revolver cıvatası üzerinden ön pime dayanarak durur. Revolverli makinede ön pim kullanılır, arka pim iptaldir.
- **Parça başı** kertmede tabla tam açılır; revolver cıvatası hiçbir pime dayanmaz, revolver kullanılmaz.
- Revolver konumu, profil tanımındaki kertme kademesiyle seçilir: 11 / 21 → konum 1 … 16 / 26 → konum 6. Onlar basamağı üst (1x) veya alt (2x) bıçağı belirler.
- Parça sonu kertmede PLC, kertmeden önce revolveri seçilen konuma çevirir ve revolverin konuma ulaşmasını bekler. Revolver hedef konuma ulaşamazsa alarm 6127 verir (PLC V26.2.12.2 ve sonrası).
- PLC kertme konumunu seçilen kademenin bıçak çapından hesaplar. Bu yüzden her kademeye o konumdaki bıçağın gerçek çapı girilmelidir.

### Ayarlar

**I.** PLC'de revolver opsiyonu aktif edilir. Standartta kapalıdır.

_(* PLC → GV_Definitons.exp *)_

- `C_CUT_TABLE_REVOLVER_INSTALLED` (* Kertme revolver opsiyonu *)

Opsiyon açıkken:

- Kertmede ön pim kullanılır; arka pim iptaldir (arka pim valf kontrolü ve arka pim piston alarmları devre dışıdır).
- Kertme kademesi tablodaki revolverli değerlerden biri olmalıdır.
- Kademenin bıçak çapı kademeye ait parametreden okunur.
- Kertme ofseti olarak `stKaliciData.fKertmeOffset` yerine bıçak çapı kullanılır.

**II.** Kertme kademesi değerleri:

| Makine     | Kademe  | Anlamı                                                                   |
| ---------- | ------- | ------------------------------------------------------------------------ |
| Revolversiz | 1       | Üst bıçak                                                                |
| Revolversiz | 2       | Alt bıçak                                                                |
| Revolverli | 11–16   | Üst bıçak. Birler basamağı revolver konumudur: 11 → konum 1 … 16 → konum 6 |
| Revolverli | 21–26   | Alt bıçak. Birler basamağı revolver konumudur: 21 → konum 1 … 26 → konum 6 |

- Kertme sütunu seçili bir profilde kademe 0 olamaz (alarm 6083).
- Revolverli makinede bu tablo dışındaki değerler (1, 2, 17, 27 vb.) geçersizdir.
- Kertme sütunu seçili olmasa bile takım 23 / 24 (`H043` / `H044`) ile uç kertme yapılan profilde kademe girilmelidir. Revolverli makinede kademe 0 bırakılırsa iş sırasında alarm 6087 / 6088 verir.

**III.** Her kademenin bıçak çapı **Parametreler** bölümünden girilir.

_(* Parametreler → 08_NOTCHING *)_

- `stKaliciData.fKertmeBicakGenislik[11]` … `[16]` (* Kertme üst bıçak çapı - kademe N (mm) *)
- `stKaliciData.fKertmeBicakGenislik[21]` … `[26]` (* Kertme alt bıçak çapı - kademe N (mm) *)
  - _(* Her kademe için o revolver konumundaki bıçağın gerçek çapı girilir. *)_
  - _(* Bıçak çapı kertme konumlarının hesabında yarıçap olarak kullanılır. *)_

**IV.** Ayar sırası:

1. Revolverdeki her bıçağın çapı ölçülür ve ilgili kademenin parametresine girilir. Kullanılmayacak kademe 0 kalabilir.
2. Profil tanımlarında istenilen profil için kertme sütunu ve kertme kademesi (11–16 veya 21–26) seçilir.
3. Deneme kesimi yapılır; kertme konumu kontrol edilir.

> **Uyarı:** Çap değeri 0 olan kademe hiçbir profile yazılmamalıdır. PLC bu kademede bıçak çapını 0 alır; kertme konumu yarıçap kadar yanlış hesaplanır, kertme yanlış yerde veya derinlikte yapılır ve çarpma riski oluşur.

**V.** İlgili alarmlar:

| Alarm | Metin                                                  | Anlamı                                                                                  |
| ----- | ------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| 6083  | Kertme Kademesi Hatalı Konum Tanımlanmış !             | İş başında kademe geçersiz. Profil tanımlarında kademeyi düzeltip işi baştan başlatın.   |
| 6087  | Parça Başı Kertme Yapılırken Hata Oluştu !             | Parça başı kertmede hata. Revolverli makinede geçersiz kademe de bu alarmı verir; kademeyi kontrol edip işi baştan verin. |
| 6088  | Parça Sonu Kertme Yapılırken Hata Oluştu !             | Parça sonu kertmede hata. Revolverli makinede geçersiz kademe de bu alarmı verir; kademeyi kontrol edip işi baştan verin. |
| 6127  | Tabla Konum Revolveri Hedef Pozisyona Ulaşamadı !      | Revolver hedef konuma gelmedi. İlgili sensörü veya hava beslemesini kontrol edin.         |

**VI.** Sürüm notu:

- Revolverli kademe denetimi (6083 için 11–16 / 21–26 aralığı, 6087 / 6088) ve revolver hatası alarmı 6127 **PLC V26.2.12.2 ve sonrasında** vardır. Daha eski PLC sürümünde geçersiz kademe alarm vermez, kertme kademe seçiminde bekler; 6083 yalnız kademe 0 için çalışır.
- Revolversiz makinede kademenin yalnız 1 veya 2 olması denetimi de V26.2.12.2 ile gelmiştir.
- Kademe 11–16 ve 21–26 için on iki bıçak çapı satırı, **PLC V26.2.12.2** ile birlikte yayımlanan `Params.csv` dosyalarında (tüm diller) bulunur. Daha eski `Params.csv` dosyasında yalnız kademe 11 ve 21 satırları görünür. 12–16 ve 22–26 kademe değişkenleri PLC V26.2.8.7'de de vardır; satırların görünmesi için PLC güncellemesi gerekmez, `Params.csv` güncellenmesi yeterlidir. Dosya değiştikten sonra Parametreler penceresi kapatılıp yeniden açılır.
