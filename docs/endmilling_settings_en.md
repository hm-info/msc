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

**II.** Required options are activated.

_(* PLC → GV_Definitons.exp *)_

- `C_OPTION_END_MILLING` (* End milling option in the machine *)
- `C_REVERSE_ENDMILLING` (* End milling blade reverse *)
- `C_ENDMILLING_BLADE_COMPRESS_SENSOR` (* End milling blade compression sensor option *)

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
  - _(* On a machine with a revolver, while working with step 11–26, the PLC replaces this value with the blade diameter of the step; see Machine with Revolver *)_
- `stKaliciData.fKertmeTolerans`
  - _(* Blade clearance value from the profile after end milling operation *)_
- `stKaliciData.fKertmeMaxVelocity`
- `stKaliciData.fKertmeMidVelocity`
- `stKaliciData.fKertmeSlowVelocity`

**II.** If `Tool23` and `Tool24` do not exist in the tool page, they are added to the database. _(* Master → DBMaster.mdb *)_

![image001](_media/endmilling/image001.png)

**III.** In profile definitions, the **end milling column** and **end milling step** are selected for the desired profile. Step values: on a machine without a revolver, 1 (upper blade) or 2 (lower blade); on a machine with a revolver, 11–16 or 21–26 _(* see Machine with Revolver *)_.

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

On a machine with a revolver on the end milling table, the blade is selected by the step number and a separate blade diameter is entered for each step.

### Steps for service

1. On **Parameters → 08_NOTCHING**, in the blade diameter row of each step (_Notch upper blade diameter - level N (mm)_ or _Notch lower blade diameter - level N (mm)_; `stKaliciData.fKertmeBicakGenislik[N]`), enter the actual diameter of the blade at that position. A step that will not be used can stay at 0.
2. On **Profiles and Macros → Profile Definitions**, select the **end milling column** and the **end milling step** for the profile (upper blade 11–16, lower blade 21–26).
3. Make a trial cut; check the end milling position and the position the revolver turns to.

Example: if the upper blade diameter is 70 mm and the blade is at revolver position 1, enter 70 in the row _Notch upper blade diameter - level 11 (mm)_ and select end milling step 11 in the profile.

The revolver position number 1–6 and the physical order of the blades are checked on the machine.

> **Warning:** A step whose diameter value is 0 must not be written to any profile. The PLC takes the blade diameter as 0 for this step; the end milling position is calculated wrong by the radius, the end milling is done at the wrong place or depth, and there is a risk of collision.

### How the revolver works

- The revolver is a 6-position stop on the cutting table (a stepped series of bolts). Each position corresponds to one end milling blade.
- The revolver matters only for **part-end** end milling. The table stops by resting on the front pin through the selected revolver bolt. On a machine with a revolver the front pin is used and the rear pin is cancelled.
- In **part-start** end milling the table opens fully; the revolver bolt does not rest on any pin and the revolver is not used.
- The revolver position is selected by the end milling step in the profile definition: 11 / 21 → position 1 … 16 / 26 → position 6. The tens digit selects the upper (1x) or lower (2x) blade.
- In part-end end milling the PLC turns the revolver to the selected position before end milling and waits for the revolver to reach it. If the revolver cannot reach the target position, alarm 6127 is given (PLC V26.2.12.2 and later).
- The PLC calculates the end milling position from the blade diameter of the selected step. For this reason the actual diameter of the blade at that position must be entered for each step.

### Settings

**I.** The revolver option is activated in the PLC. It is off in the standard.

_(* PLC → GV_Definitons.exp *)_

- `C_CUT_TABLE_REVOLVER_INSTALLED` (* End milling revolver option *)

When the option is on:

- The front pin is used for end milling; the rear pin is cancelled (rear pin valve control and rear pin piston alarms are disabled).
- The end milling step must be one of the revolver values in the table.
- The blade diameter of the step is read from the parameter of that step.
- The blade diameter is used as the end milling offset instead of `stKaliciData.fKertmeOffset`.

**II.** End milling step values:

| Machine            | Step   | Meaning                                                                         |
| ------------------ | ------ | ------------------------------------------------------------------------------- |
| Without revolver   | 1      | Upper blade                                                                     |
| Without revolver   | 2      | Lower blade                                                                     |
| With revolver      | 11–16  | Upper blade. The ones digit is the revolver position: 11 → position 1 … 16 → position 6 |
| With revolver      | 21–26  | Lower blade. The ones digit is the revolver position: 21 → position 1 … 26 → position 6 |

- In a profile with the end milling column selected, the step cannot be 0 (alarm 6083).
- On a machine with a revolver, values outside this table (1, 2, 17, 27, etc.) are invalid.
- Even if the end milling column is not selected, a step must be entered for a profile that is end milled with tool 23 / 24 (`H043` / `H044`). On a machine with a revolver, if the step is left at 0, the job gives alarm 6087 / 6088 while running.

**III.** The blade diameter of each step is entered in the **Parameters** section.

_(* Parameters → 08_NOTCHING *)_

- `stKaliciData.fKertmeBicakGenislik[11]` … `[16]` (* Notch upper blade diameter - level N (mm) *)
- `stKaliciData.fKertmeBicakGenislik[21]` … `[26]` (* Notch lower blade diameter - level N (mm) *)
  - _(* For each step, enter the actual diameter of the blade at that revolver position. *)_
  - _(* The blade diameter is used as a radius in the calculation of the end milling positions. *)_

**IV.** Setup order:

1. The diameter of each blade in the revolver is measured and entered in the parameter of the relevant step. A step that will not be used can stay at 0.
2. In profile definitions, the end milling column and the end milling step (11–16 or 21–26) are selected for the desired profile.
3. A trial cut is made; the end milling position is checked.

> **Warning:** A step whose diameter value is 0 must not be written to any profile. The PLC takes the blade diameter as 0 for this step; the end milling position is calculated wrong by the radius, the end milling is done at the wrong place or depth, and there is a risk of collision.

**V.** Related alarms:

| Alarm | Text                                                    | Meaning                                                                                   |
| ----- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 6083  | Invalid Notch Level Defined !                           | Step is invalid at job start. Correct the step in profile definitions and restart the job. |
| 6087  | Error Occurred During Front Notching !                  | Error in part-start end milling. On a machine with a revolver, an invalid step also gives this alarm; check the step and restart the job. |
| 6088  | Error Occurred During Rear Notching !                   | Error in part-end end milling. On a machine with a revolver, an invalid step also gives this alarm; check the step and restart the job. |
| 6127  | Table Positioning Revolver Could Not Reach Target Position ! | The revolver did not reach the target position. Check the relevant sensor or the air supply. |

**VI.** Version note:

- The revolver step check (11–16 / 21–26 range for 6083, and 6087 / 6088) and the revolver error alarm 6127 exist in **PLC V26.2.12.2 and later**. In an earlier PLC version an invalid step gives no alarm and the end milling waits at step selection; 6083 works only for step 0.
- The check that the step is only 1 or 2 on a machine without a revolver also came with V26.2.12.2.
- The twelve blade diameter rows for steps 11–16 and 21–26 are in the `Params.csv` files (all languages) released with **PLC V26.2.12.2**. In an older `Params.csv`, only the rows for steps 11 and 21 are shown. The variables for steps 12–16 and 22–26 also exist in PLC V26.2.8.7; a PLC update is not needed to see the rows, updating `Params.csv` is enough. After the file is changed, the Parameters window is closed and opened again.
