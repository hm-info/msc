---
title: SC224 — Job File Guide
lang: en
pdf: msc-sc224-job-file-en.pdf
---

# SC224 — Job File Guide

<div class="document-tools" markdown="1">
[Türkçe](sc224_job_file_tr.md) · **[Download PDF](downloads/msc-sc224-job-file-en.pdf)**
</div>

This guide describes the job file of the **SC224 with the MSC interface** (the machine with the DV411 screwing station). Each data row represents one part to be cut; rows with the same bar number represent parts produced from the same bar. Milling, notching, drilling and screwing operations are carried in the `nccode` field as **12-character blocks**.

## File fields

The file has **30 columns**:

```text
id;ksn;ksnbar;ktn;ktnbar;l;r;code;info;width;height;trolley;box;orientation;reinf;reinfbar;pos;prono;offno;agent;customer;date;nccode;isfix;colorcode;colorinfo;mainprofile;subcust;image;DATA1
```

MSC reads columns by their **header name**; do not rename the columns. The `;` separator is tried first; if the file cannot be read, `,` is tried. When a value is empty, preserve its column position rather than shifting later values to the left. Which label and order-information fields are used depends on the label configuration.

| Field | Description |
|---|---|
| `id` | Part identifier; increases through the job file. |
| `ksn` | Bar number. Rows sharing the same value are cut from the same bar. |
| `ksnbar` | Bar length. The last digit is the decimal place: `60000` = **6000.0 mm**. |
| `ktn` | Part sequence within the same bar. |
| `ktnbar` | Cut part length. The last digit is the decimal place: `25000` = **2500.0 mm**. |
| `l` | Cutting angle at the start of the part (example: `45`). |
| `r` | Cutting angle at the end of the part (example: `135`). |
| `code` | Profile / bar code for the part. |
| `info` | Profile or bar description. |
| `width` | Window / frame width. |
| `height` | Window / frame height. |
| `trolley` | Trolley number for the part. |
| `box` | Box / compartment number on the trolley. |
| `orientation` | Part location in the frame, such as top, bottom, right or left. |
| `reinf` | Reinforcement code. |
| `reinfbar` | Reinforcement length. |
| `pos` | Window / position number; parts of the same window share the value. |
| `prono` | Production number. |
| `offno` | Contract number. |
| `agent` | Dealer / distributor information. |
| `customer` | Customer information. |
| `date` | Date information; check its representation with the system creating the file. |
| `nccode` | **Machining / macro information.** One or more 12-character operation blocks; details below. |
| `isfix` | The example file contains `0`. |
| `colorcode` | Colour code. |
| `colorinfo` | Colour description. |
| `mainprofile` | Main profile / bar code. |
| `subcust` | Additional customer information. |
| `image` | Path to the image printed on the label. |
| `DATA1` | Additional information that may be printed on the label. |

This guide does not give a detailed colour-code table; check the colour mapping with the system creating the file.

## Bar and part sequence

| `id` | `ksn` | `ktn` | Meaning |
|---:|---:|---:|---|
| 1 | 1 | 1 | First part of the first bar |
| 2 | 1 | 2 | Second part of the first bar |
| 3 | 2 | 1 | First part of the second bar |
| 4 | 2 | 2 | Second part of the second bar |

`id` identifies the part across the file. `ktn` identifies its sequence within a bar and restarts when a new bar begins.

## Length and angle notation

- `ksnbar = 60000` → **6000.0 mm** bar length.
- `ktnbar = 25000` → **2500.0 mm** part length.
- `l = 45`, `r = 135` → start and end cutting angles, written as a single number.

The last-digit-is-decimal rule applies to `ksnbar` and `ktnbar`. Do not automatically apply the same scale to `width`, `height` and `reinfbar`; check their scale with the system creating the file.

## `nccode` — operation / macro field

Each operation is a **12-character** block. If a part has more than one operation, the blocks are written one after another.

```text
H | 52 | 01 | 01 | 03000
```

The vertical bars are for explanation only; they are not part of the field.

| Part | Character position | Length | Description |
|---|---|---:|---|
| `H` | 1 | 1 | Block start character |
| `52` | 2–3 | 2 | Tool code |
| `01` | 4–5 | 2 | Operation code |
| `01` | 6–7 | 2 | Accessory code |
| `03000` | 8–12 | 5 | Operation position; the last digit is the decimal: **300.0 mm** |

The full block for this example:

```text
H52010103000
```

Keep leading zeros: Tool is `52`, and position `3000` is written `03000`.

## SC224 tool codes

| Tool | Operation |
|---|---|
| `01`–`10` | Milling |
| `20` | Saw cutting (cutting station) |
| `41`, `42` | Gasket notching |
| `43` | Mullion notching at the start of the part |
| `44` | Mullion notching at the end of the part |
| `51` | Triple drilling |
| `52` | Screwing |
| `53` | Frame mounting hole |

Operations with a Tool code in the `20`–`29` range are executed at the cutting station (saw); the saw cutting subprograms in the `SUBS` folder use `D20`.

### Examples

Milling, two operations:

```text
H01010105000H02010110000
```

Gasket notching (`41`) and mullion notching at the start of the part (`43`):

```text
H41010100000H43010100000
```

Screwing (`52`) and triple drilling (`51`):

```text
H52010103000H51010108000
```

Frame mounting hole (`53`):

```text
H53010105000
```

Every block is 12 characters; blocks are split at the `H` character, so `H` must not appear inside a block.

If a block is shorter than 12 characters or contains non-numeric characters, MSC cannot read **any operation** of that part. The operations will be missing even if the cutting lengths are correct.

**The operation and accessory codes (`01` / `01`) and the positions in the examples above are illustrative.** They are not a universal operation list for every profile. Check what each operation code means on your machine together with [Macro Mapping](macro_mapping_en.md) and the profile's operation definitions.

## Macro G-code subprograms

Macro operations run from G-code subprograms in the machine's `CNC` folder. The main programs `ProgMilling.nc` and `ProgSaw.nc` only call the subprogram named in parameter `R1`:

```text
L=R1
M30
```

| Folder | Contents |
|---|---|
| `CNC/SUBM` | Milling macros (Tool 1–4, i.e. `D1`–`D4`) and the `Templates` subfolder |
| `CNC/SUBS` | Cutting (saw) subprograms (`D20`) |
| `CNC/SUBS_CuttingWithCylinder` | Cutting subprograms used when cutting is done with the saw cylinder |

### File naming

`SUBM` file names are `L` + tool number + operation code + accessory code. As a general rule, the tool selection (`D…`) on the second line of the file matches the first digit of the name.

| File | Tool | Operation | Accessory |
|---|---|---|---|
| `L10101.nc` | `D1` | `01` | `01` |
| `L20101.nc` | `D2` | `01` | `01` |
| `L30101.nc` | `D3` | `01` | `01` |
| `L40101.nc` | `D4` | `01` | `01` |

The `SUBM/Templates` folder contains templates you can use as a starting point: `CIRCLE_0_DEGREE`, `CIRCLE_180_DEGREE`, `DRAINAGE_45_DEGREE`, `HOLE_0_DEGREE`, `HOLE_180_DEGREE`, `RECTANGLE_180_DEGREE`, `TRIPLE_CIRCLE_180_DEGREE`.

### R parameters

The following parameters are defined at the start of each subprogram. `R1`–`R8` are not assigned in the file; they are listed as comments and supplied from outside when the macro is called. `R9` and the shape parameters (`R10` onward) are assigned fixed values in the file.

| Parameter | Description |
|---|---|
| `R1` | Subprogram name |
| `R3` | Tool radius |
| `R5` / `R6` / `R7` | Macro X / Y / Z start position |
| `R8` | Macro angle (`Q1`, C axis) |
| `R9` | Total macro length (on the X axis) |
| `R80` | If `1`, exit the code after the R parameters have been read |

Each shape has a block of eight parameters. Shape 1 uses `R10`–`R18`, shape 2 uses `R20`–`R28`, shape 3 uses `R30`–`R38`. In the table below `X` is the shape number; for example `R10` is the operation length of shape 1.

| Parameter | Description |
|---|---|
| `RX0` | Operation length (channel length) |
| `RX1` | Operation height / width |
| `RX2` | Operation diameter (for a circle) |
| `RX3` | Operation depth |
| `RX5` | X start position (except shape 1) |
| `RX7` | Operation speed, high |
| `RX8` | Operation speed, low |

The `@122 R80 K1 K5000` line in the files jumps to line `N5000` (`M17`, end of the subprogram) when `R80 = 1`; this is how the machine reads only the parameters. Positioning is done with `G00 G90 Q1=R8`, `X=R5 Z=R7` and `Y=R6`. `M15` activates the Zimmer brake of the milling C axis (RC1 on the rear channel, RC2 on the front channel).

### Example 1 — single-shape straight plunge (`L10101`)

One shape, `D1`. Operation length 30, depth 10; the Y axis plunges by the depth and retracts:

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

### Example 2 — rectangular pocket (`L40101`)

`D4`, operation length 105, height 18, depth 27. Z goes down to depth, X/Y trace the rectangle, Z retracts:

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

### Example 3 — three circles, multi-shape (`L30101`)

`D3`. Each of the three shapes has diameter 10 and depth 35; the X start of shapes 2 and 3 is 21.2. Only shape 1 is shown below:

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
    ...  (Shape 2 and Shape 3 have the same structure; R20–R28 and R30–R38)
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
    ...  (Shape 2 and Shape 3 have the same structure; R20–R28 and R30–R38)
```

### Saw cutting subprograms (`SUBS`)

The subprograms in `SUBS` cut with the saw and run with `D20`. They are defined by the Y-axis cutting position (`R19`) and ground position (`R20`), the C-axis angle (`R8`) and speed (`R17`). File names follow the same rule, `L` + tool + operation + accessory, but with six digits (`L200801`).

The cut is carried out by M commands. What they do in the PLC:

| Command | What it does in the PLC |
|---|---|
| `M71` | Runs the saw motor and cuts |
| `M81` | Saw returns |
| `M77` | Presses the clamps |
| `M87` | Releases the clamps and pulls the profile / gripper back |
| `M15` | Activates the Zimmer brake of the milling C axis (RC1 on the rear channel, RC2 on the front channel) |
| `M17` | End of the subprogram; the PLC only acknowledges it |

`M70` and `M80` appear in some `SUBS` files, but this machine's PLC software has no separate handling for these codes.

Single cut (`L200801`): the saw goes to the cutting position (`M71`), cuts, returns (`M81`) and moves to the ground position:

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

Two cuts with clamps (`L200701`): after the first cut the clamps are released and the gripper pulled back (`M87`), the C axis goes to 135°, the X axis moves by `-R5`, the clamps are pressed (`M77`) and the second cut is made:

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

These examples are taken from the machine's G-code folders. Parameter values (`R10`–`R20`, speeds, depths) vary by profile and machine; use your own machine's G-code in production.

## Example file

[Download the 30-column SC224 example CSV](downloads/SC224_Job_Example.csv)

Customer, order and profile values in the example are fictitious. The separator is `;`. Match it to your machine's profile, operation and import settings before production.

## Before importing

1. Compare the column headers and the number of fields per row with the example file; empty values must not shift later columns.
2. Check bar numbers, part sequence within each bar, bar / part lengths and cutting angles.
3. Verify that the profile and main profile codes match the correct definitions on the machine.
4. Check that `nccode` blocks are **12 characters** and the Tool code is written with **2 digits**; keep leading zeros.
5. Check that the tool codes match the SC224 table (`20` cutting, `41`–`44` notching, `51`–`53` drilling / screwing).
6. After importing, check the lengths and operation view in the part list.

[MSC home page](home-en.md) · [Macro Mapping](macro_mapping_en.md)
