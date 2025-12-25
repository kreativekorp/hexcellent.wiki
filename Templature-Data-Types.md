### Decimal Fixed-Length Integer Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `DNIB`             | `BIND`             | [`d`]`nib`[`be`\|`le`]       | decimal nibble                   | &#x2713; |
| `DBYT`             | `TYBD`             | [`d`]`byte`[`be`\|`le`]      | decimal byte                     | &#x2713; |
| `DWRD`             | `DRWD`             | [`d`]`short`[`be`\|`le`]     | decimal integer, 16-bit          | &#x2713; |
| `DLNG`             | `GNLD`             | [`d`]`int`[`be`\|`le`]       | decimal integer, 32-bit          | &#x2713; |
| `DLLG`             | `GLLD`             | [`d`]`long`[`be`\|`le`]      | decimal integer, 64-bit          | &#x2713; |
| `DI`_mn_           | _nm_`ID`           | [`d`]`int`_mn_[`be`\|`le`]   | decimal integer, _mn_-bit        | &#x2713; |
| `DS`_mn_           | _nm_`SD`           | [`d`]`sint`_mn_[`be`\|`le`]  | decimal integer, signed          | &#x2713; |
| `DU`_mn_           | _nm_`UD`           | [`d`]`uint`_mn_[`be`\|`le`]  | decimal integer, unsigned        | &#x2713; |

Decimal values are signed by default, but may be specified as unsigned using the `DU`_mn_ type constant or `duint`_mn_ type keyword.

### Hexadecimal Fixed-Length Integer Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `HNIB`             | `BINH`             | `hnib`[`be`\|`le`]           | hexadecimal nibble               | &#x2713; |
| `HBYT`             | `TYBH`             | `hbyte`[`be`\|`le`]          | hexadecimal byte                 | &#x2713; |
| `HWRD`             | `DRWH`             | `hshort`[`be`\|`le`]         | hexadecimal integer, 16-bit      | &#x2713; |
| `HLNG`             | `GNLH`             | `hint`[`be`\|`le`]           | hexadecimal integer, 32-bit      | &#x2713; |
| `HLLG`             | `GLLH`             | `hlong`[`be`\|`le`]          | hexadecimal integer, 64-bit      | &#x2713; |
| `HI`_mn_           | _nm_`IH`           | `hint`_mn_[`be`\|`le`]       | hexadecimal integer, _mn_-bit    | &#x2713; |
| `HS`_mn_           | _nm_`SH`           | `hsint`_mn_[`be`\|`le`]      | hexadecimal integer, signed      | &#x2713; |
| `HU`_mn_           | _nm_`UH`           | `huint`_mn_[`be`\|`le`]      | hexadecimal integer, unsigned    | &#x2713; |

Hexadecimal values are unsigned by default, but may be specified as signed using the `HS`_mn_ type constant or `hsint`_mn_ type keyword.

### Octal Fixed-Length Integer Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `ONIB`             | `BINO`             | `onib`[`be`\|`le`]           | octal nibble                     | &#x2713; |
| `OBYT`             | `TYBO`             | `obyte`[`be`\|`le`]          | octal byte                       | &#x2713; |
| `OWRD`             | `DRWO`             | `oshort`[`be`\|`le`]         | octal integer, 16-bit            | &#x2713; |
| `OLNG`             | `GNLO`             | `oint`[`be`\|`le`]           | octal integer, 32-bit            | &#x2713; |
| `OLLG`             | `GLLO`             | `olong`[`be`\|`le`]          | octal integer, 64-bit            | &#x2713; |
| `OI`_mn_           | _nm_`IO`           | `oint`_mn_[`be`\|`le`]       | octal integer, _mn_-bit          | &#x2713; |
| `OS`_mn_           | _nm_`SO`           | `osint`_mn_[`be`\|`le`]      | octal integer, signed            | &#x2713; |
| `OU`_mn_           | _nm_`UO`           | `ouint`_mn_[`be`\|`le`]      | octal integer, unsigned          | &#x2713; |

Octal values are unsigned by default, but may be specified as signed using the `OS`_mn_ type constant or `osint`_mn_ type keyword.

### Binary Fixed-Length Integer Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `BNIB`             | `BINB`             | `bnib`[`be`\|`le`]           | binary nibble                    | &#x2713; |
| `BBYT`             | `TYBB`             | `bbyte`[`be`\|`le`]          | binary byte                      | &#x2713; |
| `BWRD`             | `DRWB`             | `bshort`[`be`\|`le`]         | binary integer, 16-bit           | &#x2713; |
| `BLNG`             | `GNLB`             | `bint`[`be`\|`le`]           | binary integer, 32-bit           | &#x2713; |
| `BLLG`             | `GLLB`             | `blong`[`be`\|`le`]          | binary integer, 64-bit           | &#x2713; |
| `BI`_mn_           | _nm_`IB`           | `bint`_mn_[`be`\|`le`]       | binary integer, _mn_-bit         | &#x2713; |
| `BS`_mn_           | _nm_`SB`           | `bsint`_mn_[`be`\|`le`]      | binary integer, signed           | &#x2713; |
| `BU`_mn_           | _nm_`UB`           | `buint`_mn_[`be`\|`le`]      | binary integer, unsigned         | &#x2713; |

Binary values are unsigned by default, but may be specified as signed using the `BS`_mn_ type constant or `bsint`_mn_ type keyword.

### Alignment Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `ANIB`             | `BINA`             | `anib`[`be`\|`le`]           | align to nibble boundary         | &#x2713; |
| `ABYT`             | `TYBA`             | `abyte`[`be`\|`le`]          | align to byte boundary           | &#x2713; |
| `AWRD`             | `DRWA`             | `ashort`[`be`\|`le`]         | align to word boundary, 16-bit   | &#x2713; |
| `ALNG`             | `GNLA`             | `aint`[`be`\|`le`]           | align to word boundary, 32-bit   | &#x2713; |
| `ALLG`             | `GLLA`             | `along`[`be`\|`le`]          | align to word boundary, 64-bit   | &#x2713; |
| `AL`_mn_           | _nm_`LA`           | `align`_mn_[`be`\|`le`]      | align to word boundary, _mn_-bit | &#x2713; |

Alignment fields are not visible in the editor. Bits or bytes inserted for alignment are filled with zeroes.

### Filler Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `FBIT`             | `TIBF`             | `fbit`[`be`\|`le`]           | filler bit                       | &#x2713; |
| `FNIB`             | `BINF`             | `fnib`[`be`\|`le`]           | filler nibble                    | &#x2713; |
| `FBYT`             | `TYBF`             | `fbyte`[`be`\|`le`]          | filler byte                      | &#x2713; |
| `FWRD`             | `DRWF`             | `fshort`[`be`\|`le`]         | filler word, 16-bit              | &#x2713; |
| `FLNG`             | `GNLF`             | `fint`[`be`\|`le`]           | filler word, 32-bit              | &#x2713; |
| `FLLG`             | `GLLF`             | `flong`[`be`\|`le`]          | filler word, 64-bit              | &#x2713; |
| `FL`_mn_           | _nm_`LF`           | `fill`_mn_[`be`\|`le`]       | filler word, _mn_-bit            | &#x2713; |

Filler fields are not visible in the editor. Filler bits or bytes are filled with zeroes.

### Boolean Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `BBIT`             | `TIBB`             | `bbit`[`be`\|`le`]           | boolean bit                      | &#x2713; |
| `BOOL`             | `LOOB`             | `bool`[`be`\|`le`]           | boolean word, 16-bit, true=$0100 | &#x2713; |
| `BL`_mn_           | _nm_`LB`           | `bool`_mn_[`be`\|`le`]       | boolean word, _mn_-bit, true=+1  | &#x2713; |
| `BN`_mn_           | _nm_`NB`           | `fbool`_mn_[`be`\|`le`]      | boolean word, _mn_-bit, true=-1  | &#x2713; |

### Fixed-Point Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `FX`_mn_           | _nm_`XF`           | `fixed`_mn_[`be`\|`le`]      | decimal fixed-point number       | &#x2713; |

Fixed-point types use half of the bit width for the integer part and half of the bit width for the fractional part.

### Floating-Point Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `MFLT`             | `TLFM`             | `mfloat`[`be`\|`le`]         | micro float (s1.e2.m1)           | &#x2713; |
| `NFLT`             | `TLFN`             | `nfloat`[`be`\|`le`]         | NVidia float (s1.e5.m2)          | &#x2713; |
| `HFLT`             | `TLFH`             | `hfloat`[`be`\|`le`]         | half float (s1.e5.m10)           | &#x2713; |
| `BFLT`             | `TLFB`             | `bfloat`[`be`\|`le`]         | bfloat (s1.e8.m7)                | &#x2713; |
| `TFLT`             | `TLFT`             | `tfloat`[`be`\|`le`]         | TensorFloat (s1.e8.m10)          | &#x2713; |
| `AFLT`             | `TLFA`             | `afloat`[`be`\|`le`]         | ATI float (s1.e7.m16)            | &#x2713; |
| `PFLT`             | `TLFP`             | `pfloat`[`be`\|`le`]         | PXR float (s1.e8.m15)            | &#x2713; |
| `SFLT`             | `TLFS`             | `sfloat`[`be`\|`le`]         | single float (s1.e8.m23)         | &#x2713; |
| `DFLT`             | `TLFD`             | `dfloat`[`be`\|`le`]         | double float (s1.e11.m52)        | &#x2713; |
| `QFLT`             | `TLFQ`             | `qfloat`[`be`\|`le`]         | quadruple float (s1.e15.m112)    | &#x2713; |
| `OFLT`             | `TLFO`             | `ofloat`[`be`\|`le`]         | octuple float (s1.e19.m236)      | &#x2713; |
| `FP`_mn_           | _nm_`PF`           | `float`_mn_[`be`\|`le`]      | custom float (see table below)   | &#x2713; |

All floating-point formats follow IEEE 754 semantics.

The following additional formats are available using the `FP`_mn_ type:

| Bit Width  | Sign | Exponent | Mantissa |
| ---------- | ---- | -------- | -------- |
| 3          | 1    | 1        | 1        |
| 4          | 1    | 2        | 1        |
| 5          | 1    | 2        | 2        |
| 6          | 1    | 3        | 2        |
| 7          | 1    | 3        | 3        |
| 8          | 1    | 4        | 3        |
| 10         | 1    | 4        | 5        |
| 12         | 1    | 5        | 6        |
| 14         | 1    | 5        | 8        |
| 16         | 1    | 5        | 10       |
| 20         | 1    | 6        | 13       |
| 24         | 1    | 7        | 16       |
| 28         | 1    | 8        | 19       |
| 32         | 1    | 8        | 23       |
| 40         | 1    | 9        | 30       |
| 48         | 1    | 10       | 37       |
| 56         | 1    | 11       | 44       |
| 64         | 1    | 11       | 52       |
| 80         | 1    | 12       | 67       |
| 96         | 1    | 13       | 82       |

### Variable-Length Numeric Types

| Type Const (BE) | Type Const (LE) | Type Keyword               | Description                               | Packable |
| --------------- | --------------- | -------------------------- | ----------------------------------------- | -------- |
| `DIVL`          | `LVID`          | [`d`]\(`be`\|`le`\)`b128`  | decimal variable-length integer           | &#x2717; |
| `DSVL`          | `LVSD`          | [`d`]`s`(`be`\|`le`)`b128` | decimal variable-length integer, signed   | &#x2717; |
| `DUVL`          | `LVUD`          | [`d`]`u`(`be`\|`le`)`b128` | decimal variable-length integer, unsigned | &#x2717; |
| `HIVL`          | `LVIH`          | `h`(`be`\|`le`)`b128`      | hex variable-length integer               | &#x2717; |
| `HSVL`          | `LVSH`          | `hs`(`be`\|`le`)`b128`     | hex variable-length integer, signed       | &#x2717; |
| `HUVL`          | `LVUH`          | `hu`(`be`\|`le`)`b128`     | hex variable-length integer, unsigned     | &#x2717; |
| `OIVL`          | `LVIO`          | `o`(`be`\|`le`)`b128`      | octal variable-length integer             | &#x2717; |
| `OSVL`          | `LVSO`          | `os`(`be`\|`le`)`b128`     | octal variable-length integer, signed     | &#x2717; |
| `OUVL`          | `LVUO`          | `ou`(`be`\|`le`)`b128`     | octal variable-length integer, unsigned   | &#x2717; |
| `BIVL`          | `LVIB`          | `b`(`be`\|`le`)`b128`      | binary variable-length integer            | &#x2717; |
| `BSVL`          | `LVSB`          | `bs`(`be`\|`le`)`b128`     | binary variable-length integer, signed    | &#x2717; |
| `BUVL`          | `LVUB`          | `bu`(`be`\|`le`)`b128`     | binary variable-length integer, unsigned  | &#x2717; |
| `VLPD`          | `DPLV`          | `vlpd`[`be`\|`le`]         | variable-length packed decimal, unsigned  | &#x2717; |
| `VLFP`          | `PFLV`          | `vlfp`[`be`\|`le`]         | variable-length floating point            | &#x2717; |

Big-endian variable-length integers look like:

    1saaaaaa 1bbbbbbb ... 1yyyyyyy 0zzzzzzz = saaaaaabbbbbbb...yyyyyyyzzzzzzz

Little-endian variable-length integers look like:

    1zzzzzzz 1yyyyyyy ... 1bbbbbbb 0saaaaaa = saaaaaabbbbbbb...yyyyyyyzzzzzzz

Where `s` is the sign (for signed integers) or the largest place value (for unsigned integers).

Variable-length packed decimal integers encode two decimal digits per byte:

| Bit Pattern | Description                      | Tens Digit | Ones Digit |
| ----------- | -------------------------------- | ---------- | ---------- |
| `abc0def`   | two small digits                 | `0abc`     | `0def`     |
| `abc100f`   | one small digit, one large digit | `0abc`     | `100f`     |
| `dec101f`   | one large digit, one small digit | `100c`     | `0def`     |
| `10c111f`   | two large digits                 | `100c`     | `100f`     |

Variable-length floating point numbers start with a single header byte which encodes the sign of the mantissa, the base (binary or decimal), the sign of the exponent, and the integer part of the mantissa:

<img src="https://github.com/kreativekorp/hexcellent/blob/main/wiki/vlfpsld.svg" width="245" height="144"> <img src="https://github.com/kreativekorp/hexcellent/blob/main/wiki/vlfplld.svg" width="245" height="144"> <img src="https://github.com/kreativekorp/hexcellent/blob/main/wiki/vlfpnan.svg" width="245" height="115">

| Bit Pattern | Base    | Description                                         | Value                                             |
| ----------- | ------- | --------------------------------------------------- | ------------------------------------------------- |
| `s000abc0`  | binary  | small leading digit, zero exponent, no fraction     | (-1)<sup>`s`</sup> · `0abc.0`                     |
| `s000abc1`  | binary  | small leading digit, zero exponent, fraction        | (-1)<sup>`s`</sup> · `0abc.m`                     |
| `s001abc0`  | binary  | small leading digit, positive exponent, no fraction | (-1)<sup>`s`</sup> · `0abc.0` · 2<sup>+_n_</sup>  |
| `s001abc1`  | binary  | small leading digit, positive exponent, fraction    | (-1)<sup>`s`</sup> · `0abc.m` · 2<sup>+_n_</sup>  |
| `s010abc0`  | binary  | small leading digit, negative exponent, no fraction | (-1)<sup>`s`</sup> · `0abc.0` · 2<sup>-_n_</sup>  |
| `s010abc1`  | binary  | small leading digit, negative exponent, fraction    | (-1)<sup>`s`</sup> · `0abc.m` · 2<sup>-_n_</sup>  |
| `s01100c0`  | binary  | large leading digit, zero exponent, no fraction     | (-1)<sup>`s`</sup> · `100c.0`                     |
| `s01100c1`  | binary  | large leading digit, zero exponent, fraction        | (-1)<sup>`s`</sup> · `100c.m`                     |
| `s01101c0`  | binary  | large leading digit, positive exponent, no fraction | (-1)<sup>`s`</sup> · `100c.0` · 2<sup>+_n_</sup>  |
| `s01101c1`  | binary  | large leading digit, positive exponent, fraction    | (-1)<sup>`s`</sup> · `100c.m` · 2<sup>+_n_</sup>  |
| `s01110c0`  | binary  | large leading digit, negative exponent, no fraction | (-1)<sup>`s`</sup> · `100c.0` · 2<sup>-_n_</sup>  |
| `s01110c1`  | binary  | large leading digit, negative exponent, fraction    | (-1)<sup>`s`</sup> · `100c.m` · 2<sup>-_n_</sup>  |
| `s0111100`  | binary  | NaN, infinity, no payload                           | (-1)<sup>`s`</sup> · ∞                            |
| `s0111101`  | binary  | NaN, quiet, with payload                            | quiet NaN                                         |
| `s0111110`  | binary  | NaN, canonical, no payload                          | canonical NaN                                     |
| `s0111111`  | binary  | NaN, signaling, with payload                        | signaling NaN                                     |
| `s100abc0`  | decimal | small leading digit, zero exponent, no fraction     | (-1)<sup>`s`</sup> · `0abc.0`                     |
| `s100abc1`  | decimal | small leading digit, zero exponent, fraction        | (-1)<sup>`s`</sup> · `0abc.m`                     |
| `s101abc0`  | decimal | small leading digit, positive exponent, no fraction | (-1)<sup>`s`</sup> · `0abc.0` · 10<sup>+_n_</sup> |
| `s101abc1`  | decimal | small leading digit, positive exponent, fraction    | (-1)<sup>`s`</sup> · `0abc.m` · 10<sup>+_n_</sup> |
| `s110abc0`  | decimal | small leading digit, negative exponent, no fraction | (-1)<sup>`s`</sup> · `0abc.0` · 10<sup>-_n_</sup> |
| `s110abc1`  | decimal | small leading digit, negative exponent, fraction    | (-1)<sup>`s`</sup> · `0abc.m` · 10<sup>-_n_</sup> |
| `s11100c0`  | decimal | large leading digit, zero exponent, no fraction     | (-1)<sup>`s`</sup> · `100c.0`                     |
| `s11100c1`  | decimal | large leading digit, zero exponent, fraction        | (-1)<sup>`s`</sup> · `100c.m`                     |
| `s11101c0`  | decimal | large leading digit, positive exponent, no fraction | (-1)<sup>`s`</sup> · `100c.0` · 10<sup>+_n_</sup> |
| `s11101c1`  | decimal | large leading digit, positive exponent, fraction    | (-1)<sup>`s`</sup> · `100c.m` · 10<sup>+_n_</sup> |
| `s11110c0`  | decimal | large leading digit, negative exponent, no fraction | (-1)<sup>`s`</sup> · `100c.0` · 10<sup>-_n_</sup> |
| `s11110c1`  | decimal | large leading digit, negative exponent, fraction    | (-1)<sup>`s`</sup> · `100c.m` · 10<sup>-_n_</sup> |
| `s1111100`  | decimal | NaN, infinity, no payload                           | (-1)<sup>`s`</sup> · ∞                            |
| `s1111101`  | decimal | NaN, quiet, with payload                            | quiet NaN                                         |
| `s1111110`  | decimal | NaN, canonical, no payload                          | canonical NaN                                     |
| `s1111111`  | decimal | NaN, signaling, with payload                        | signaling NaN                                     |

If the value has an exponent, the header byte is followed by the exponent _n_ as an unsigned variable-length integer.

If the least significant bit is set, the header byte and exponent (if present) are followed by the fractional part of the mantissa `m` (or the payload of a quiet or signaling NaN) as an unsigned variable-length integer (for binary values) or as an unsigned variable-length packed decimal integer (for decimal values).

### Enum Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `EBIT`             | `TIBE`             | `ebit`[`be`\|`le`]           | enum bit                         | &#x2713; |
| `ENIB`             | `BINE`             | `enib`[`be`\|`le`]           | enum nibble                      | &#x2713; |
| `EBYT`             | `TYBE`             | `ebyte`[`be`\|`le`]          | enum byte                        | &#x2713; |
| `EWRD`             | `DRWE`             | `eshort`[`be`\|`le`]         | enum word, 16-bit                | &#x2713; |
| `ELNG`             | `GNLE`             | `eint`[`be`\|`le`]           | enum word, 32-bit                | &#x2713; |
| `ELLG`             | `GLLE`             | `elong`[`be`\|`le`]          | enum word, 64-bit                | &#x2713; |
| `EN`_mn_           | _nm_`NE`           | `enum`_mn_[`be`\|`le`]       | enum word, _mn_-bit              | &#x2713; |
| `ENMV`             | `VMNE`             | -                            | enum value                       | &#x2713; |
| `ENME`             | `EMNE`             | -                            | enum end                         | &#x2713; |

In binary form, an enum field must be followed by one or more enum value fields and an enum end field, e.g.:

    06 53 65 61 73 6F 6E              "Season"      45 42 59 54  'EBYT'
    0A 31 20 2D 20 57 69 6E 74 65 72  "1 - Winter"  45 4E 4D 56  'ENMV'
    0A 32 20 2D 20 53 70 72 69 6E 67  "2 - Spring"  45 4E 4D 56  'ENMV'
    0A 33 20 2D 20 53 75 6D 6D 65 72  "3 - Summer"  45 4E 4D 56  'ENMV'
    0A 34 20 2D 20 41 75 74 75 6D 6E  "4 - Autumn"  45 4E 4D 56  'ENMV'
    05 2A 2A 2A 2A 2A                 "*****"       45 4E 4D 45  'ENME'

In text form, enum values are given after the type and name in curly braces, e.g.:

    ebytebe Season {
        `1 - Winter`,
        `2 - Spring`,
        `3 - Summer`,
        `4 - Autumn`,
    } `*****`;

Enum values are assigned numeric values given at the start or end of the value string or inside brackets within the value string. If no such numeric value is found within the value string, the next highest value is used. The following examples are equivalent to the above example:

    ebytebe Season {
        `Winter = 1`,
        `Spring = 2`,
        `Summer = 3`,
        `Autumn = 4`,
    } `*****`;

    ebytebe Season {
        `(1) Winter`,
        `(2) Spring`,
        `(3) Summer`,
        `(4) Autumn`,
    } `*****`;

    ebytebe Season {
        `Winter [1]`,
        `Spring [2]`,
        `Summer [3]`,
        `Autumn [4]`,
    } `*****`;

    ebytebe Season {
        `{1} Winter`,
        `{2} Spring`,
        `{3} Summer`,
        `{4} Autumn`,
    } `*****`;

    ebytebe Season {
        `Winter;1`,
        `Spring`,
        `Summer`,
        `Autumn`,
    } `*****`;

### Character Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `CHAR`             | `RAHC`             | `char`[`be`\|`le`]           | one byte of characters           | &#x2717; |
| `WCHR`             | `RHCW`             | `wchar`[`be`\|`le`]          | two bytes of characters          | &#x2717; |
| `TNAM`             | `MANT`             | `tname`[`be`\|`le`]          | four bytes of characters (FCC)   | &#x2717; |
| `SYMB`             | `BMYS`             | `symbol`[`be`\|`le`]         | eight bytes of characters (ECC)  | &#x2717; |
| `UCHR`             | `RHCU`             | `uchar`[`be`\|`le`]          | UCS-2 character; UTF-16 codeunit | &#x2717; |
| `LCHR`             | `RHCL`             | `lchar`[`be`\|`le`]          | UCS-4 character; UTF-32 codeunit | &#x2717; |
| `CH`_mn_           | _nm_`HC`           | `char`_mn_[`be`\|`le`]       | (_mn_/8) bytes of characters     | &#x2717; |

Character types (except for `UCHR` and `LCHR`) use the template's current text encoding, which defaults to MacRoman. This can be changed with a `CSET` or `charset` field.

### String Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `PSTR`             | `RTSP`             | `pstring`[`be`\|`le`]        | Pascal string, 8-bit length      | &#x2717; |
| `ESTR`             | `RTSE`             | `epstring`[`be`\|`le`]       | Pascal string, even length       | &#x2717; |
| `OSTR`             | `RTSO`             | `opstring`[`be`\|`le`]       | Pascal string, odd length        | &#x2717; |
| `P`_xyz_           | _zyx_`P`           | `pstring`_lmn_[`be`\|`le`]   | Pascal string, fixed length      | &#x2717; |
| `WSTR`             | `RTSW`             | `wstring`[`be`\|`le`]        | Pascal string, 16-bit length     | &#x2717; |
| `EWST`             | `TSWE`             | `ewstring`[`be`\|`le`]       | Pascal string, even length       | &#x2717; |
| `OWST`             | `TSWO`             | `owstring`[`be`\|`le`]       | Pascal string, odd length        | &#x2717; |
| `W`_xyz_           | _zyx_`W`           | `wstring`_lmn_[`be`\|`le`]   | Pascal string, fixed length      | &#x2717; |
| `MSTR`             | `RTSM`             | `mstring`[`be`\|`le`]        | Pascal string, 24-bit length     | &#x2717; |
| `EMST`             | `TSME`             | `emstring`[`be`\|`le`]       | Pascal string, even length       | &#x2717; |
| `OMST`             | `TSMO`             | `omstring`[`be`\|`le`]       | Pascal string, odd length        | &#x2717; |
| `M`_xyz_           | _zyx_`M`           | `mstring`_lmn_[`be`\|`le`]   | Pascal string, fixed length      | &#x2717; |
| `LSTR`             | `RTSL`             | `lstring`[`be`\|`le`]        | Pascal string, 32-bit length     | &#x2717; |
| `ELST`             | `TSLE`             | `elstring`[`be`\|`le`]       | Pascal string, even length       | &#x2717; |
| `OLST`             | `TSLO`             | `olstring`[`be`\|`le`]       | Pascal string, odd length        | &#x2717; |
| `L`_xyz_           | _zyx_`L`           | `lstring`_lmn_[`be`\|`le`]   | Pascal string, fixed length      | &#x2717; |
| `CSTR`             | `RTSC`             | `cstring`[`be`\|`le`]        | C string (null-terminated)       | &#x2717; |
| `ECST`             | `TSCE`             | `ecstring`[`be`\|`le`]       | C string, even length            | &#x2717; |
| `OCST`             | `TSCO`             | `ocstring`[`be`\|`le`]       | C string, odd length             | &#x2717; |
| `C`_xyz_           | _zyx_`C`           | `cstring`_lmn_[`be`\|`le`]   | C string, fixed length           | &#x2717; |
| `N`_xyz_           | _zyx_`N`           | `nstring`_lmn_[`be`\|`le`]   | null-padded fixed-length string  | &#x2717; |
| `S`_xyz_           | _zyx_`S`           | `sstring`_lmn_[`be`\|`le`]   | space-padded fixed-length string | &#x2717; |
| `TEXT`             | `TXET`             | `text`[`be`\|`le`]           | unterminated string              | &#x2717; |

String types use the template's current text encoding, which defaults to MacRoman. This can be changed with a `CSET` or `charset` field.

Line endings are converted to and from the template's current line ending, which defaults to carriage return. This can be changed with a `LINE` or `newline` field.

Fixed lengths in type constants are given in uppercase hexadecimal and in type keywords are given in decimal. They do not include the length of a Pascal string but do include the null terminator of a C string.

The `C`_xyz_ and _zyx_`C` type constants conflict when _z_ is `C`. In this case the big-endian interpretation is used. It is recommended to only use the big-endian version of this type. (Endianness does not affect C strings.)

A `TEXT` field consumes all remaining data and can only occur at the end of the template.

### Hex Dump Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `H`_xyz_           | _zyx_`H`           | `hex`_lmn_[`be`\|`le`]       | binary data, fixed length        | &#x2717; |
| `HEXD`             | `DXEH`             | `hexdump`[`be`\|`le`]        | binary data, unlimited length    | &#x2717; |

Fixed lengths in type constants are given in uppercase hexadecimal and in type keywords are given in decimal.

A `HEXD` field consumes all remaining data and can only occur at the end of the template.

### Geometry Types

| Type Constant  | Type Keyword   | Description                              | Encoding (UC=MSB, LC=LSB)    | Packable |
| -------------- | -------------- | ---------------------------------------- | ---------------------------- | -------- |
| `PT2D`         | `point2Dbe`    | QuickDraw point                          | `YY yy XX xx`                | &#x2717; |
| `PT3D`         | `point3Dbe`    | 3D point                                 | `ZZ zz YY yy XX xx`          | &#x2717; |
| `RECT`         | `rectbe`       | QuickDraw rectangle                      | `TT tt LL ll BB bb RR rr`    | &#x2717; |
| `D2TP`         | `point2Dle`    | QuickDraw point, reversed endianness     | `xx XX yy YY`                | &#x2717; |
| `D3TP`         | `point3Dle`    | 3D point, reversed endianness            | `xx XX yy YY zz ZZ`          | &#x2717; |
| `TCER`         | `rectle`       | QuickDraw rectangle, reversed endianness | `rr RR bb BB ll LL tt TT`    | &#x2717; |

### Color Types

| Type Constant  | Type Keyword   | Description                              | Encoding                     | Packable |
| -------------- | -------------- | ---------------------------------------- | ---------------------------- | -------- |
| `RGB4`         | `rgb444be`     | RGB color, 12-bit (4 bits per channel)   | `xxxxrrrr ggggbbbb`          | &#x2717; |
| `4BGR`         | `rgb444le`     | RGB color, 12-bit (4 bits per channel)   | `ggggbbbb xxxxrrrr`          | &#x2717; |
| `BGR4`         | `bgr444be`     | RGB color, 12-bit (4 bits per channel)   | `xxxxbbbb ggggrrrr`          | &#x2717; |
| `4RGB`         | `bgr444be`     | RGB color, 12-bit (4 bits per channel)   | `ggggrrrr xxxxbbbb`          | &#x2717; |
| `RGB5`         | `rgb555be`     | RGB color, 15-bit (5 bits per channel)   | `xrrrrrgg gggbbbbb`          | &#x2717; |
| `5BGR`         | `rgb555le`     | RGB color, 15-bit (5 bits per channel)   | `gggbbbbb xrrrrrgg`          | &#x2717; |
| `BGR5`         | `bgr555be`     | RGB color, 15-bit (5 bits per channel)   | `xbbbbbgg gggrrrrr`          | &#x2717; |
| `5RGB`         | `bgr555le`     | RGB color, 15-bit (5 bits per channel)   | `gggrrrrr xbbbbbgg`          | &#x2717; |
| `RGB6`         | `rgb565be`     | RGB color, 16-bit (5-6-5)                | `rrrrrggg gggbbbbb`          | &#x2717; |
| `6BGR`         | `rgb565le`     | RGB color, 16-bit (5-6-5)                | `gggbbbbb rrrrrggg`          | &#x2717; |
| `BGR6`         | `bgr565be`     | RGB color, 16-bit (5-6-5)                | `bbbbbggg gggrrrrr`          | &#x2717; |
| `6RGB`         | `bgr565le`     | RGB color, 16-bit (5-6-5)                | `gggrrrrr bbbbbggg`          | &#x2717; |
| `RGBC`         | `rgb888be`     | RGB color, 24-bit (8 bits per channel)   | `rr gg bb`                   | &#x2717; |
| `CBGR`         | `rgb888le`     | RGB color, 24-bit (8 bits per channel)   | `bb gg rr`                   | &#x2717; |
| `BGRC`         | `bgr888be`     | RGB color, 24-bit (8 bits per channel)   | `bb gg rr`                   | &#x2717; |
| `CRGB`         | `bgr888le`     | RGB color, 24-bit (8 bits per channel)   | `rr gg bb`                   | &#x2717; |
| `XRGB`         | `xrgb8888be`   | RGB color, 32-bit with padding           | `xx rr gg bb`                | &#x2717; |
| `BGRX`         | `xrgb8888le`   | RGB color, 32-bit with padding           | `bb gg rr xx`                | &#x2717; |
| `XBGR`         | `xbgr8888be`   | RGB color, 32-bit with padding           | `xx bb gg rr`                | &#x2717; |
| `RGBX`         | `xbgr8888le`   | RGB color, 32-bit with padding           | `rr gg bb xx`                | &#x2717; |
| `ARGB`         | `argb8888be`   | RGB color, 32-bit with alpha             | `aa rr gg bb`                | &#x2717; |
| `BGRA`         | `argb8888le`   | RGB color, 32-bit with alpha             | `bb gg rr aa`                | &#x2717; |
| `ABGR`         | `abgr8888be`   | RGB color, 32-bit with alpha             | `aa bb gg rr`                | &#x2717; |
| `RGBA`         | `abgr8888le`   | RGB color, 32-bit with alpha             | `rr gg bb aa`                | &#x2717; |
| `RGBc`         | `rgb161616be`  | RGB color, 48-bit (16 bits per channel)  | `RR rr GG gg BB bb`          | &#x2717; |
| `cBGR`         | `rgb161616le`  | RGB color, 48-bit (16 bits per channel)  | `bb BB gg GG rr RR`          | &#x2717; |
| `BGRc`         | `bgr161616be`  | RGB color, 48-bit (16 bits per channel)  | `BB bb GG gg RR rr`          | &#x2717; |
| `cRGB`         | `bgr161616le`  | RGB color, 48-bit (16 bits per channel)  | `rr RR gg GG bb BB`          | &#x2717; |

### List Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `ZCNT`             | `TNCZ`             | `zcount`[`be`\|`le`]         | list count, 16-bit, zero-based   | &#x2717; |
| `ZC`_mn_           | _nm_`CZ`           | `zcount`_mn_[`be`\|`le`]     | list count, _mn_-bit, zero-based | &#x2717; |
| `OCNT`             | `TNCO`             | `ocount`[`be`\|`le`]         | list count, 16-bit, one-based    | &#x2717; |
| `OC`_mn_           | _nm_`CO`           | `ocount`_mn_[`be`\|`le`]     | list count, _mn_-bit, one-based  | &#x2717; |
| `LSTC`             | `CTSL`             | `listc`[`be`\|`le`]          | counted list                     | &#x2717; |
| `LSTZ`             | `ZTSL`             | `listz`[`be`\|`le`]          | null-terminated list             | &#x2717; |
| `LSTB`             | `BTSL`             | `list`[`be`\|`le`]           | unterminated list                | &#x2717; |
| `LSTE`             | `ETSL`             | -                            | list end                         | &#x2717; |

A "zero-based" list count actually starts at -1 for an empty list. A "one-based" list count starts at 0 for an empty list.

A list count field must be followed by a counted list field. A counted list field must be preceded by a list count field.

In binary form, a list field must be followed by one or more data fields and a list end field, e.g.:

    05 43 6F 75 6E 74     "Count"   4F 43 4E 54  'OCNT'
    05 2A 2A 2A 2A 2A     "*****"   4C 53 54 43  'LSTC'
    06 41 20 42 79 74 65  "A Byte"  48 42 59 54  'HBYT'
    05 2A 2A 2A 2A 2A     "*****"   4C 53 54 45  'LSTE'

    05 2A 2A 2A 2A 2A     "*****"   4C 53 54 5A  'LSTZ'
    06 41 20 42 79 74 65  "A Byte"  48 42 59 54  'HBYT'
    05 2A 2A 2A 2A 2A     "*****"   4C 53 54 45  'LSTE'

    05 2A 2A 2A 2A 2A     "*****"   4C 53 54 42  'LSTB'
    06 41 20 42 79 74 65  "A Byte"  48 42 59 54  'HBYT'
    05 2A 2A 2A 2A 2A     "*****"   4C 53 54 45  'LSTE'

In text form, data fields are given after the type and name in curly braces, e.g.:

    ocountbe Count;
    listc `*****` {
        hbytebe `A Byte`;
    } `*****`;

    listz `*****` {
        hbytebe `A Byte`;
    } `*****`;

    list `*****` {
        hbytebe `A Byte`;
    } `*****`;

A `LSTB` list consumes all remaining data and can only occur at the end of the template.

### Packed Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `PCKB`             | `BKCP`             | `packed`[`be`\|`le`]         | packed data structure begin      | &#x2717; |
| `PCKE`             | `EKCP`             | -                            | packed data structure end        | &#x2717; |

In binary form, a `PCKB` field must be followed by one or more packable data fields and a `PCKE` field, e.g.:

    05 2A 2A 2A 2A 2A  "*****"  50 43 4B 42  'PCKB'
    04 48 69 67 68     "High"   48 4E 49 42  'HNIB'
    03 4C 6F 77        "Low"    48 4E 49 42  'HNIB'
    05 2A 2A 2A 2A 2A  "*****"  50 43 4B 45  'PCKE'

In text form, data fields are given after the type and name in curly braces, e.g.:

    packedbe `*****` {
        hnibbe High;
        hnibbe Low;
    } `*****`;

Data fields within a packed data structure must have the same endianness as the structure itself.

### Conditional Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `CONB`             | `BNOC`             | `if`                         | Condition begin ("if")           | &#x2717; |
| `CONC`             | `CNOC`             | `elif`                       | Condition continue ("else if")   | &#x2717; |
| `COND`             | `DNOC`             | `else`                       | Condition default ("else")       | &#x2717; |
| `CONE`             | `ENOC`             | -                            | Condition end                    | &#x2717; |
| `CASB` or `SELB`   | `BSAC` or `BLES`   | `switch`                     | Switch begin                     | &#x2717; |
| `CASC` or `SELC`   | `CSAC` or `CLES`   | `case`                       | Switch case                      | &#x2717; |
| `CASD` or `SELD`   | `DSAC` or `DLES`   | `default`                    | Switch default                   | &#x2717; |
| `CASE` or `SELE`   | `ESAC` or `ELES`   | -                            | Switch end                       | &#x2717; |

For "begin" and "continue" fields, the label is an expression used to determine if the case applies. For "default" and "end" fields, the label is ignored.

In binary form, conditional blocks look like:

    09 54 68 65 20 56 61 6C 75 65                    "The Value"        44 42 59 54  'DBYT'
    0F 60 54 68 65 20 56 61 6C 75 65 60 20 3D 20 31  "`The Value` = 1"  43 4F 4E 42  'CONB'
    08 48 65 78 20 42 79 74 65                       "Hex Byte"         48 42 59 54  'HBYT'
    0F 60 54 68 65 20 56 61 6C 75 65 60 20 3D 20 32  "`The Value` = 2"  43 4F 4E 43  'CONC'
    0A 4F 63 74 61 6C 20 42 79 74 65                 "Octal Byte"       4F 42 59 54  'OBYT'
    05 2A 2A 2A 2A 2A                                "*****"            43 4F 4E 44  'COND'
    0B 42 69 6E 61 72 79 20 42 79 74 65              "Binary Byte"      42 42 59 54  'BBYT'
    05 2A 2A 2A 2A 2A                                "*****"            43 4F 4E 45  'CONE'

    09 54 68 65 20 56 61 6C 75 65                    "The Value"        44 42 59 54  'DBYT'
    0B 60 54 68 65 20 56 61 6C 75 65 60              "`The Value`"      53 45 4C 42  'SELB'
    01 31                                            "1"                53 45 4C 43  'SELC'
    08 48 65 78 20 42 79 74 65                       "Hex Byte"         48 42 59 54  'HBYT'
    01 32                                            "2"                53 45 4C 43  'SELC'
    0A 4F 63 74 61 6C 20 42 79 74 65                 "Octal Byte"       4F 42 59 54  'OBYT'
    05 2A 2A 2A 2A 2A                                "*****"            53 45 4C 44  'SELD'
    0B 42 69 6E 61 72 79 20 42 79 74 65              "Binary Byte"      42 42 59 54  'BBYT'
    05 2A 2A 2A 2A 2A                                "*****"            53 45 4C 45  'SELE'

In text form, conditional blocks look like:

    bytebe `The Value`;
    if (`The Value` = 1) {
        hbytebe `Hex Byte`;
    } elif (`The Value` = 2) {
        obytebe `Octal Byte`;
    } else `*****` {
        bbytebe `Binary Byte`;
    } `*****`;

    bytebe `The Value`;
    switch (`The Value`) {
        case 1:
            hbytebe `Hex Byte`;
        case 2:
            obytebe `Octal Byte`;
        default `*****`:
            bbytebe `Binary Byte`;
    } `*****`;

Cases in a switch block do not fall through.

### Static Element Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `HDG1`             | `1GDH`             | `h1`                         | Heading 1                        | &#x2713; |
| `HDG2`             | `2GDH`             | `h2`                         | Heading 2                        | &#x2713; |
| `HDG3`             | `3GDH`             | `h3`                         | Heading 3                        | &#x2713; |
| `HDG4`             | `4GDH`             | `h4`                         | Heading 4                        | &#x2713; |
| `HDG5`             | `5GDH`             | `h5`                         | Heading 5                        | &#x2713; |
| `HDG6`             | `6GDH`             | `h6`                         | Heading 6                        | &#x2713; |
| `PARA`             | `ARAP`             | `p`                          | Paragraph                        | &#x2713; |
| `SEPA`             | `APES`             | `hr`                         | Horizontal rule                  | &#x2713; |

These field types add informational content to the editor but do not affect the data stream.

### Metadata Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `COMM`             | `MMOC`             | `rem`                        | Comment                          | &#x2713; |
| `META`             | `ATEM`             | `meta`                       | Metadata                         | &#x2713; |
| `CSET`             | `TESC`             | `charset`                    | Set text encoding                | &#x2713; |
| `LINE`             | `ENIL`             | `newline`                    | Set line ending                  | &#x2713; |
| -                  | -                  | `endianness`                 | Set default endianness           | &#x2713; |

Comment and metadata fields are ignored.

Text encoding fields are used to set the text encoding of character and string data fields. The default is MacRoman.

Line ending fields are used to set the line ending of string data fields. The default is carriage return. Possible values are:

| Identifier | Line Ending |
| ---------- | ----------- |
| `crlf`     | U+000D+000A |
| `cr`       | U+000D      |
| `lf`       | U+000A      |
| `nl`       | U+0085      |
| `nel`      | U+0085      |
| `lsep`     | U+2028      |
| `psep`     | U+2029      |

Endianness fields apply only to templates in text form. They set the endianness of data fields for which endianness is not specified. The default is big-endian. The `endianness` keyword must be followed by a `be`, `le`, `big`, or `little` keyword.

It is generally recommended to set the text encoding, line ending, and endianness at the beginning of any new templates you create.

In binary form:

    0C 57 69 6E 64 6F 77 73 2D 31 32 35 32  "Windows-1252"  43 53 45 54  'CSET'
    04 43 52 4C 46                          "CRLF"          4C 49 4E 45  'LINE'

In text form:

    charset "Windows-1252";
    newline crlf;
    endianness little;

