---
title: MSC — End Milling Settings
lang: en
pdf: msc-endmilling-settings-en.pdf
---

# End Milling Settings

<div class="document-tools" markdown="1">
[Türkçe](endmilling_settings_tr.md) · **[Download PDF](downloads/msc-endmilling-settings-en.pdf)**
</div>

## PLC

**I.** The end milling axis, namely `1K1`, is a homed axis.

For the build options see PLC commissioning (end of the page).

## MSC

**I.** Required parameters for end milling positioning must be set.

_(* Parameters → Cutting Station *)_

- `stKaliciData.PosLmtMin_1K1`
- `stKaliciData.PosLmtMax_1K1`
  - _(* 1K1 limits are changed from persistent data, limits cannot be changed from TSM program. *)_
  - _(* Max. limit position should be set so that the End Milling Forward Sensor will not detect it. *)_
- `stKaliciData.fKertmeOffset`
  - _(* Offset value used for the profile to reach the end milling position *)_
- `stKaliciData.fKertmeCenterPosition`
  - _(* Position where the end milling blade passes through the zero point of the table *)_
- `stKaliciData.fKertmeProfilGenislik`
  - _(* Maximum width dimension of the profiles to be end milled *)_
- `stKaliciData.fKertmeBicakCap`
  - _(* Diameter of the large blade in end milling *)_
  - _(* On a machine with a revolver, while working with level 11–26, the PLC replaces this value with the blade diameter of the level; see Machine with Revolver *)_
- `stKaliciData.fKertmeTolerans`
  - _(* Blade clearance value from the profile after end milling operation *)_
- `stKaliciData.fKertmeMaxVelocity`
- `stKaliciData.fKertmeMidVelocity`
- `stKaliciData.fKertmeSlowVelocity`

**II.** If `Tool23` and `Tool24` do not exist in the tool page, they are added to the database. _(* Master → DBMaster.mdb *)_

![image001](_media/endmilling/image001.png)

**III.** In profile definitions, the **Notch** box and **Notch Level** are set for the desired profile. Level values: on a machine without a revolver, 1 (upper blade) or 2 (lower blade); on a machine with a revolver, 11–16 or 21–26 _(* see Machine with Revolver *)_.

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

On a machine with a revolver on the end milling table, the blade is selected by the level number and a separate blade diameter is entered for each level.

### What does the level number mean? (example: 11)

The level number appears in two places.

1. **It is written in the profile definition** (Profiles and Macros → Profile Definitions, "Notch Level" column). It tells which blade and which revolver position are used for that profile. The tens digit selects the blade: 1 = upper blade, 2 = lower blade. The ones digit is the revolver position (1–6). So 11 = upper blade, revolver position 1; 21 = lower blade, revolver position 1; 13 = upper blade, revolver position 3.
2. **It has a counterpart in the parameters** (Parameters → 08_NOTCHING, for example the row "Notch upper blade diameter - level 11 (mm)"; `stKaliciData.fKertmeBicakGenislik[11]`). The diameter of the blade at that position is entered here; the machine calculates the end milling position from this diameter.

Example: if level 11 is selected in the profile and the "level 11" row contains 70, before part-end end milling the machine turns the revolver to position 1, uses the upper blade and takes the blade diameter as 70 mm.

| Level | Blade | Revolver position | Row where the diameter is entered |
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

1. On **Parameters > 08_NOTCHING**, in the row **Notch upper blade diameter - level N (mm)** (levels 11–16) or **Notch lower blade diameter - level N (mm)** (levels 21–26) of each level that will be used, enter the measured actual diameter of the blade at that position in mm. Enter a positive value (for example 70 or 140). This is not an offset or fine-tuning value. A level that will not be used can stay at 0.
2. On **Profile Definitions**, set the **Notch** box and the **Notch Level** for the profile (see below).
3. Make a trial cut; check the end milling position and the position the revolver turns to.
4. If the **Notch Level** of the profile differs from the last confirmed level, warning 6333 appears during feeding; the machine waits and the Start lamp blinks. Check that the blade matching the level defined in the profile is installed (replace the blade if needed), then press and hold the **Start** button for 3 seconds. The warning clears, the machine continues and remembers this level. After the machine is switched on again, the warning also appears once for the first profile that has a level; confirm it in the same way.

**Notch box and Notch Level (Profile Definitions):**

- Tick **Notch** if both ends of every part of the profile are to be end milled. **Notch Level** must then be entered (it cannot be 0).
- If **Notch** is not ticked, end milling is done only where the job file uses tool 23 (part start, `H043`) or tool 24 (part end, `H044`). **Notch Level** still selects the blade for these operations, so it must be entered in this case too.

> **Warning:** A level whose diameter value is 0 or negative (for example -2) must not be left in the row or written to any profile. The machine uses the entered value as it is and does not check it; the blade diameter is used to calculate the end milling position and the blade travel, so a wrong value moves the end milling to the wrong place or depth and there is a risk of collision. On a machine with a revolver there is no separate end milling offset; if the end milling position is wrong, first check the entered diameter against the actual blade.

### How the revolver works

- The revolver is a 6-position stop on the cutting table (a stepped series of bolts). Each position corresponds to one end milling blade.
- The revolver matters only for **part-end** end milling. The table stops by resting on the front pin through the selected revolver bolt. On a machine with a revolver the front pin is used and the rear pin is cancelled.
- In **part-start** end milling the table opens fully; the revolver bolt does not rest on any pin and the revolver is not used.
- In part-end end milling the PLC turns the revolver to the position of the level before end milling and waits for the revolver to reach it. If the revolver cannot reach the target position, alarm 6127 is given.

### Settings

On a machine with a revolver (for the PLC build option see PLC commissioning):

- The front pin is used for end milling; the rear pin is cancelled (rear pin valve control and rear pin piston alarms are disabled).
- The blade diameter is used as the end milling offset instead of `stKaliciData.fKertmeOffset`.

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

_(* PLC → GV_Definitons.exp *)_

- `C_OPTION_END_MILLING` (* End milling option in the machine *)
- `C_REVERSE_ENDMILLING` (* End milling blade reverse *)
- `C_ENDMILLING_BLADE_COMPRESS_SENSOR` (* End milling blade compression sensor option *)
- `C_CUT_TABLE_REVOLVER_INSTALLED` (* End milling revolver option; off in the standard, turned on only on a machine with a revolver *)
