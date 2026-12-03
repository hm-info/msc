---
title: MSC — Profil Tanımları
lang: tr
pdf: msc-profile-definitions-tr.pdf
---

# Profil Tanımları

<div class="document-tools" markdown="1">
[English](profile_definitions_en.md) · **[PDF indir](downloads/msc-profile-definitions-tr.pdf)**
</div>

## 5. Profil Tanımları

### 5.r. Profil Çalışma Modu (Prf. Çalışma Modu)

Bu sütun numerik veri alır. Bu veriler PLC tarafında bitlerine ayrılarak kullanılır. Ortak kullanılacak çalışmaların decimal(Dec) değerleri toplanarak sütuna yazılır.


| Bit | Dec |Açıklama                                        | SC220_80 plcvar                       |
| --- | --- |----------------------------------------------- | ------------------------------------- |
| 0   | 1   | *iptal*                                        | *iptal*                               |
| 1   | 2   | *iptal*                                        | *iptal*                               |
| 2   | 4   | *iptal*                                        | *iptal*                               |
| 3   | 8   | Boşaltma tutucudaki dayama baskı ileri         | bBosaltmaTutucuArkaDayamaPistonuAktif |
| 4   | 16  | Besleme Tutucu dik olarak çalışsın             | bTutucu90DerecedeCalis                |
| 5   | 32  | Yükleme yan baskıları profil sürerken kullanma | bYuklemeGrubuYanBaskilarSurmedeKapali |


### 5.t. Yükleme Baskı Modu (LoadClampModes)

Bu sütun aşağı açılan listeden değer alır. Yükleme istasyonundaki baskıların basma senaryolarını değiştirir.

| Option | Açıklama                                          | SC220_80 plcvar                   |
| ------ | ------------------------------------------------- | --------------------------------- |
| 0      | Açıklama                                          |                                   |
| 2      | Yükleme istasyonu **önce dikey baskılar** basar   | bYuklemeGrubuUstBaskilarOncelikli |
| 3      | Yükleme istasyonu ??????                          | bProfilDesteklemeAktif            |
| 4      | Yükleme istasyonu önce profili dikleme aktif olur | bProfilDikmeAktif                 |


### Finn Offset (ProfT6)

Bu sütun sayı alır (mm). Profilin parça boyu düzeltmesidir: **+1 parça 1 mm uzun, −1 parça 1 mm kısa** kesilir. Açıdan bağımsızdır, 90° kesimde de uygulanır.

| Sütun | SC220_80 plcvar |
| ----- | --------------- |
| ProfT6 (Finn Offset) | `stProfileBoyData.fSpecialPar2` → `fFinnOffset` |

- Değer çubuk yüklenirken okunur; değiştirdikten sonra yeni yüklenen çubukta geçerli olur.
- Sınır ±5 mm'dir; dışındaki değer uyarı vermeden ±5'e indirilir.
- Ondalık ayırıcı MSC bilgisayarının bölge ayarına bağlıdır. İngilizce bölge ayarında nokta yazılır (`0.5`); virgül (`0,5`) 5 olarak okunur.
- Bazı makinelerin dil dosyasında sütun başlığı "Low pressure" / "Düşük basınç" görünür; aynı sütundur.
- Boy düzeltmesi yalnız bu özelliği içeren PLC sürümünde vardır (`C_FINN_BOY_AYARI`). Eski sürümde değer parça boyunu değiştirmez, açılı kesimde parçalar arasındaki boşluğu artırır. PLC güncellenmeden önce sıfırdan farklı Finn Offset değerleri kontrol edilir; güncellemeden sonra bu profiller o kadar uzun/kısa kesilir.
