# SAS V5 XPORT (`TS-140`) Binary Layout: Exact `IBM 360` Hexadecimal Floating-Point & Special Missing (`.A–.Z`) Decoding

Every regulatory clinical trial submission (`FDA`, `PMDA`, `EMA`) relying on **SAS Version 5 XPORT (`.xpt`)** files follows the public 80-byte fixed-record binary specification (`TS-140`). Unlike modern IEEE-754 binary files, SAS V5 XPT stores **all numeric values** as **Big-Endian 8-byte IBM System/360 base-16 hexadecimal floating-point numbers** — plus **28 distinct SAS missing-value bit patterns**.

---

## 1. 80-Byte Fixed Record Structure (`TS-140`)

Every `.xpt` file is strictly a sequence of 80-byte ASCII-padded blocks:

1. **Library Header Record (`80B`):** `HEADER RECORD*******LIBRARY HEADER RECORD!!!!!!!000000000000000000000000000000  `
2. **Real Header Metadata (`160B`):** Creation OS, SAS release, and `DDMMMYY:HH:MM:SS` timestamps.
3. **Member Header + Descriptor (`240B`):** Dataset name (max 8 chars in V5), 40-char dataset label, and dataset type.
4. **NAMESTR Header (`80B`) + `140`-Byte Variable Descriptors:** Declares each variable's `ntype` (`1` = Numeric, `2` = Character), `nlng` (byte width), `nname` (`8B`), `nlabel` (`40B`), `nform` (`8B` SAS format), `nfl`/`nfd`, and `npos` (0-based row offset).
5. **OBS Header (`80B`) + Packed Observation Records:** Concatenated fixed-width rows padded to an 80-byte multiple with ASCII space `0x20`.

---

## 2. Exact `IBM 360` Base-16 Float -> `IEEE-754` Double Math

An 8-byte IBM 360 floating-point word `[b0, b1, b2, b3, b4, b5, b6, b7]` encodes:
- **Bit 7 of `b0`:** Sign bit `S` (`1` = negative, `0` = positive).
- **Bits 6..0 of `b0`:** Excess-64 base-16 exponent `E` (`exponent16 = (b0 & 0x7F) - 64`).
- **Bytes `b1..b7` (56 bits):** Unsigned hexadecimal fraction `F` in `[0, 1)`, shifted so `value = (-1)^S * (F / 2^56) * 16^(E - 64)`.

Using exact binary scaling (`16^k = 2^(4k)`), IEEE-754 conversion has zero decimal drift:

```kotlin
val signBit = (b0 and 0x80) != 0
val exp16 = (b0 and 0x7F) - 64
val mantissa56: Long = /* unsigned 56-bit big-endian integer from b1..b7 */
val magnitude = Math.scalb(mantissa56.toDouble(), exp16 * 4 - 56)
val result = if (signBit) -magnitude else magnitude
```

---

## 3. Preserving All 28 SAS Missing Values (`.`, `._`, `.A`–`.Z`)

Before interpreting an 8-byte numeric slot as an IBM float, check whether bytes `b1..b7` are all `0x00`:

| Byte `b0` (Hex) | ASCII Char | SAS Missing Representation |
| :---: | :---: | :--- |
| `0x2E` | `'.'` | Standard SAS missing (`.`) |
| `0x5F` | `'_'` | Special missing underscore (`._`) |
| `0x41`–`0x5A` | `'A'`–`'Z'` | Special missing letters (`.A` through `.Z`, e.g., `.N` = Not Done, `.U` = Unknown) |
| `0x00` (all 8 bytes `0`) | — | Exact numeric zero (`0.0`) |

Many generic viewers collapse `.A`–`.Z` into `NaN` or empty cells, silently erasing clinical missing-reason audit trails. **XptPrism** preserves every SAS missing code verbatim in the Observations Grid, `Dataset-JSON v1.1` round-trips, and semantic diffs.

---

## 4. Decoding SAS Dates (`1960-01-01` Epoch)

SAS stores dates as signed day counts from **`1960-01-01`** (`0 = 1960-01-01`), datetimes as seconds from `1960-01-01T00:00:00`, and times as seconds since midnight. When a variable carries formats such as `DATE9.`, `YYMMDD10.`, `IS8601DA.`, `DATETIME20.`, or `TIME8.`, XptPrism displays the human-readable ISO date/time directly beside the raw numeric value.

---

*Inspect `.xpt` files 100% offline inside PyCharm, DataGrip, or IntelliJ IDEA with **[XptPrism CDISC XPT Viewer](https://ediprism.github.io/xpt/)**.*
