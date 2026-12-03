---
title: MSC — Profile Definitions
lang: en
pdf: msc-profile-definitions-en.pdf
---

# Profile Definitions

<div class="document-tools" markdown="1">
[Türkçe](profile_definitions_tr.md) · **[Download PDF](downloads/msc-profile-definitions-en.pdf)**
</div>

## 5. Profile Definitions

### 5.r. Profile Working Mode (Prf. Working Mode)

This column accepts numeric data. This data is used by dividing it into bits on the PLC side. The decimal (Dec) values of the operations to be used together are added and written to the column.


| Bit | Dec | Description                                           | SC220_80 plcvar                       |
| --- | --- | ----------------------------------------------------- | ------------------------------------- |
| 0   | 1   | *cancelled*                                           | *cancelled*                           |
| 1   | 2   | *cancelled*                                           | *cancelled*                           |
| 2   | 4   | *cancelled*                                           | *cancelled*                           |
| 3   | 8   | Unloading holder rear support clamp forward           | bBosaltmaTutucuArkaDayamaPistonuAktif |
| 4   | 16  | Feeding holder works vertically                       | bTutucu90DerecedeCalis                |
| 5   | 32  | Do not use loading side clamps while profile sliding | bYuklemeGrubuYanBaskilarSurmedeKapali |


### 5.t. Loading Clamp Mode (LoadClampModes)

This column takes values from the drop-down list. It changes the clamping scenarios of the clamps at the loading station.

| Option | Description                                              | SC220_80 plcvar                   |
| ------ | -------------------------------------------------------- | --------------------------------- |
| 0      | Description                                              |                                   |
| 2      | Loading station clamps **vertical clamps first**         | bYuklemeGrubuUstBaskilarOncelikli |
| 3      | Loading station ??????                                   | bProfilDesteklemeAktif            |
| 4      | Loading station profile straightening is activated first | bProfilDikmeAktif                 |



### Finn Offset (ProfT6)

This column takes a number (mm). It is a length correction for the profile: **+1 makes the part 1 mm longer, −1 makes it 1 mm shorter**. It does not depend on the angle and is applied to 90° cuts as well.

| Column | SC220_80 plcvar |
| ------ | --------------- |
| ProfT6 (Finn Offset) | `stProfileBoyData.fSpecialPar2` → `fFinnOffset` |

- The value is read when the bar is loaded; after a change it applies from the next loaded bar.
- The limit is ±5 mm; a value outside it is reduced to ±5 without a warning.
- The decimal separator follows the regional setting of the MSC PC. With English regional settings use a point (`0.5`); a comma (`0,5`) is read as 5.
- On some machines the language file shows the column header as "Low pressure"; it is the same column.
- The length correction exists only in PLC versions that include this feature (`C_FINN_BOY_AYARI`). In older versions the value does not change the part length; it increases the gap between parts on angled cuts. Before a PLC update, check profiles with a non-zero Finn Offset: after the update they are cut that much longer/shorter.
