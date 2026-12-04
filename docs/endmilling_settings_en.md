---
title: MSC — End Milling Settings (NR241 / NR242)
lang: en
pdf: msc-endmilling-settings-en.pdf
---

# End Milling Settings (NR241 / NR242)

<div class="document-tools" markdown="1">
[Türkçe](endmilling_settings_tr.md) · **[Download PDF](downloads/msc-endmilling-settings-en.pdf)**
</div>

> This page is for **NR241 and NR242**. For SC220-80 end milling settings, see [SC220-80 end milling calibration](https://hm-info.github.io/sc220-80/endmilling_calibration_en.html).

## PLC

**I.** The end milling axis, namely `1K1`, is a homed axis.

For the build options see PLC commissioning (end of the page).

## MSC

**I.** End milling positioning is set on **Parameters → 08_NOTCHING**. These are the rows that are set.

- `stKaliciData.PosLmtMin_1K1` — 1K1 axis minimum limit position (mm)
- `stKaliciData.PosLmtMax_1K1` — 1K1 axis maximum limit position (mm)
  - _(* The 1K1 software limits come from these rows. *)_
  - _(* The blade forward sensor is waited for while the axis moves to the minimum limit. The maximum limit is the other end. *)_
- `stKaliciData.KertmeEkseniHomePoz` — Kertme ekseni home pozisyonu (mm)
- `stKaliciData.KertmeBicakKilitPoz` — Kertme ekseni park ve bıçak kilit pozisyonu (mm)
  - _(* When end milling finishes, the blade parks at this position. *)_
- `stKaliciData.fKertmeOffset` — Head Part Notching offset (mm)
  - _(* On a machine without a revolver this is the profile's X shift: the value is added to the cut position. *)_
  - _(* On a machine with a revolver this row is not used. The X shift is the blade diameter of the selected level; see Machine with Revolver. *)_
- `stKaliciData.fKertmeBicakGenislik[11]` … `[16]` and `[21]` … `[26]` — Notch upper/lower blade diameter - level N (mm)
  - _(* The screen name says diameter. On a machine with a revolver this row is the fine adjustment of the notch position; the measured blade diameter (such as 70 or 140) is not written here. *)_
  - _(* The number itself is added to the cut position. Writing 70 or 140 shifts the profile by that much, and part-start end milling is done in the wrong place. *)_
  - _(* Half of the number is added to the 1K1 slowdown point. A fixed 10 mm is added on top. Writing −2 leaves the slowdown at profile width + 9 mm: the blade enters the profile at maximum speed and goes back to fast speed before it has left the profile. The X0 pull-back before end milling is the cut position + 49 mm. *)_
  - _(* 0 skips the X shift. A level that will not be used stays at 0 and is not written on a profile. *)_
- `stKaliciData.fKertmeMaxVelocity` — Head Part Notching Max Speed (mm/s)
  - _(* Fast speed of K1. Used for part-start and part-end end milling. *)_
- `stKaliciData.fKertmeSlowVelocity` — Head Part Notching Slow Speed (mm/s)
  - _(* Cutting speed of K1. Used for part-start and part-end end milling. *)_

There is no separate row for these, and they are not set: mid speed (`fKertmeMidVelocity`), end milling centre position (`fKertmeCenterPosition`), end milling tolerance (`fKertmeTolerans`), profile width (`fKertmeProfilGenislik`). `fKertmeTolerans` does not enter the 1K1 calculation; the slowdown allowance is a fixed 10 mm. There is also no single `fKertmeBicakCap` row; the internal diameter is filled from this level row, and the same number is the X shift.

**II.** If `Tool23` and `Tool24` do not exist in the tool page, they are added to the database. _(* Master → DBMaster.mdb *)_

![image001](_media/endmilling/image001.png)

**III.** In profile definitions, the **Notch** box and **Notch Level** are set for the desired profile. Level values: on a machine without a revolver, 1 (upper blade) or 2 (lower blade); on a machine with a revolver, 11–16 or 21–26 _(* see Machine with Revolver *)_.

_(* On SC220-80 the same column (ProfT6) is Finn Offset, not the notch level; see [Profile Definitions](profile_definitions_en.md). *)_

![image003](_media/endmilling/image003.png)
_(* Profiles and Macros → Profile Definitions *)_

**IV.** End milling macros are defined. Select `Tool23` for part start; select `Tool24` for part end.

![image005](_media/endmilling/image005.png)
_(* Profiles and Macros → Macro Definitions *)_

**V.** End milling macros to be processed are defined for the profile to be end milled.

![image007](_media/endmilling/image007.png)
_(* Profiles and Macros → Profile-Macro Definitions *)_

**VI.** In the work file, `H043` must be used for part start and `H044` for part end.

![image009](_media/endmilling/image009.png)

## Machine with Revolver

On a machine with a revolver on the end milling table, the blade is selected by the level number and a separate value is entered for each level.

### What does the level number mean? (example: 11)

The level number appears in two places.

1. **It is written in the profile definition** (Profiles and Macros → Profile Definitions, "Notch Level" column). It tells which blade and which revolver position are used for that profile. The tens digit selects the blade: 1 = upper blade, 2 = lower blade. The ones digit is the revolver position (1–6). So 11 = upper blade, revolver position 1; 21 = lower blade, revolver position 1; 13 = upper blade, revolver position 3.
2. **It has a counterpart in the parameters** (Parameters → 08_NOTCHING, for example the row "Notch upper blade diameter - level 11 (mm)"; `stKaliciData.fKertmeBicakGenislik[11]`). The measured diameter is not entered. The fine adjustment of the notch position is entered (a few mm, and it may be negative). The number itself is the profile's X shift. The "Head Part Notching offset" row is not used on a revolver. Half of the number is added to the 1K1 slowdown point; the fixed allowance is 10 mm.

Example: if the profile level is 11 and the row is −2, before part-end end milling the revolver turns to position 1, the upper blade is used, and the profile shifts 2 mm from the cut position. The slowdown point is the profile width + 9 mm. Writing 70 on the same row shifts the profile by 70 mm.

| Level | Blade | Revolver position | Row where the value is entered |
| ----- | ----- | ----------------- | --------------------------------- |
| 11 | Upper | Position 1 | _Notch upper blade diameter - level 11 (mm)_ |
| 12 | Upper | Position 2 | _Notch upper blade diameter - level 12 (mm)_ |
| 13 | Upper | Position 3 | _Notch upper blade diameter - level 13 (mm)_ |
| 14 | Upper | Position 4 | _Notch upper blade diameter - level 14 (mm)_ |
| 15 | Upper | Position 5 | _Notch upper blade diameter - level 15 (mm)_ |
| 16 | Upper | Position 6 | _Notch upper blade diameter - level 16 (mm)_ |
| 21 | Lower | Position 1 | _Notch lower blade diameter - level 21 (mm)_ |
| 22 | Lower | Position 2 | _Notch lower blade diameter - level 22 (mm)_ |
| 23 | Lower | Position 3 | _Notch lower blade diameter - level 23 (mm)_ |
| 24 | Lower | Position 4 | _Notch lower blade diameter - level 24 (mm)_ |
| 25 | Lower | Position 5 | _Notch lower blade diameter - level 25 (mm)_ |
| 26 | Lower | Position 6 | _Notch lower blade diameter - level 26 (mm)_ |

The revolver position number 1–6 and the physical order of the blades are checked on the machine.

### Steps for service

1. On **Parameters > 08_NOTCHING**, in the row **Notch upper blade diameter - level N (mm)** (levels 11–16) or **Notch lower blade diameter - level N (mm)** (levels 21–26) of each level that will be used, do not enter the measured diameter. Enter the fine adjustment of the notch position (a few mm; it may be negative). A diameter such as 70 or 140 shifts the profile by that much. A level that will not be used stays at 0 and is not written on a profile.
2. On **Profile Definitions**, set the **Notch** box and the **Notch Level** for the profile (see below).
3. Make a trial cut; check the end milling position and the position the revolver turns to.
4. If the **Notch Level** of the profile differs from the last confirmed level, warning 6333 appears during feeding; the machine waits and the Start lamp blinks. Check that the blade matching the level defined in the profile is installed (replace the blade if needed), then press and hold the **Start** button for 3 seconds. The warning clears, the machine continues and remembers this level. After the machine is switched on again, the warning also appears once for the first profile that has a level; confirm it in the same way.

**Notch box and Notch Level (Profile Definitions):**

- Tick **Notch** if both ends of every part of the profile are to be end milled. **Notch Level** must then be entered (it cannot be 0).
- If **Notch** is not ticked, end milling is done only where the job file uses tool 23 (part start, `H043`) or tool 24 (part end, `H044`). **Notch Level** still selects the blade for these operations, so it must be entered in this case too.

> **Warning:** The screen name says diameter; on a machine with a revolver the row is the X shift. The measured diameter is not written; the fine adjustment is written. A level at 0 is not written on a profile. After the value is changed, the first end milling is run at low speed and checked by eye: half of the number also moves the 1K1 slowdown point, and the fixed allowance is 10 mm.

### How the revolver works

- The revolver is a 6-position stop on the cutting table (a stepped series of bolts). Upper and lower are two separate blades. The ones digit is the stop position (1–6), not a separate blade. 11 and 21 are both position 1: one is the upper blade, the other is the lower blade.
- The revolver matters only for **part-end** end milling. The table stops by resting on the front pin through the selected revolver bolt. On a machine with a revolver the front pin is used and the rear pin is cancelled.
- In **part-start** end milling the table opens fully; the revolver bolt does not rest on any pin and the revolver is not used.
- In part-end end milling the PLC turns the revolver to the position of the level before end milling and waits for the revolver to reach it. If the revolver cannot reach the target position, alarm 6127 is given.

### Settings

On a machine with a revolver (for the PLC build option see PLC commissioning):

- The front pin is used for end milling; the rear pin is cancelled (rear pin valve control and rear pin piston alarms are disabled).
- Head Part Notching offset (`stKaliciData.fKertmeOffset`) is not used on a revolver. The number in the level row is itself the profile's X shift, and half of it is the 1K1 slowdown allowance. The extra allowance is a fixed 10 mm. The measured blade diameter is not written in this row.

**I.** Level rules:

- On a machine with a revolver, the level must be one of the values in the table above; other values (1, 2, 17, 27, etc.) are invalid.
- In a profile with the **Notch** box ticked, the level cannot be 0 (alarm 6083).
- Even if the **Notch** box is not ticked, a level must be entered for a profile that is end milled with tool 23 / 24 (`H043` / `H044`). On a machine with a revolver, if the level is left at 0, the job gives alarm 6087 / 6088 while running.

**II.** Related alarms:

| Alarm | Text                                                    | Meaning                                                                                   |
| ----- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 6083  | Invalid Notch Level Defined !                           | Level is invalid at job start. Correct the level in profile definitions and restart the job. |
| 6087  | Error Occurred During Front Notching !                  | Error in part-start end milling. On a machine with a revolver, an invalid level also gives this alarm; check the level and restart the job. |
| 6088  | Error Occurred During Rear Notching !                   | Error in part-end end milling. On a machine with a revolver, an invalid level also gives this alarm; check the level and restart the job. |
| 6127  | Table Positioning Revolver Could Not Reach Target Position ! | The revolver did not reach the target position. Check the relevant sensor or the air supply. |
| 6333  | Installed Notch Blade Is Incompatible With Profile Definition ! | During feeding, the end milling level of the profile differs from the last confirmed level. The machine waits and the Start lamp blinks. Check that the blade matching the level in the profile is installed (replace the blade if needed), then press and hold the Start button for 3 seconds; the warning clears and the machine continues. |

## PLC commissioning (for engineers)

**I.** Required options are activated.

_(* PLC → GV_DEFINITIONS.EXP *)_

- `C_OPTION_END_MILLING` (* End milling option in the machine *)
- `C_REVERSE_ENDMILLING` (* End milling blade reverse *)
- `C_ENDMILLING_BLADE_COMPRESS_SENSOR` (* End milling blade compression sensor option *)
- `C_CUT_TABLE_REVOLVER_INSTALLED` (* End milling revolver option; off in the standard, turned on only on a machine with a revolver *)
