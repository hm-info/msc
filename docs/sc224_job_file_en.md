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
| `41`, `42` | Gasket notching |
| `43` | Mullion notching at the start of the part |
| `44` | Mullion notching at the end of the part |
| `51` | Triple drilling |
| `52` | Screwing |
| `53` | Frame mounting hole |

This machine has **no V-cutting**; the V-cutting tool code (`20`) is not used.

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

## Example file

[Download the 30-column SC224 example CSV](downloads/SC224_Job_Example.csv)

Customer, order and profile values in the example are fictitious. The separator is `;`. Match it to your machine's profile, operation and import settings before production.

## Before importing

1. Compare the column headers and the number of fields per row with the example file; empty values must not shift later columns.
2. Check bar numbers, part sequence within each bar, bar / part lengths and cutting angles.
3. Verify that the profile and main profile codes match the correct definitions on the machine.
4. Check that `nccode` blocks are **12 characters** and the Tool code is written with **2 digits**; keep leading zeros.
5. Check that the tool codes match the SC224 table (`41`–`44` notching, `51`–`53` drilling / screwing).
6. After importing, check the lengths and operation view in the part list.

[MSC home page](home-en.md) · [Macro Mapping](macro_mapping_en.md)
