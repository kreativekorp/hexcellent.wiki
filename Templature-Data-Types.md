### Decimal Fixed-Length Integer Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `DNIB`             | `BIND`             | [`d`]`nib`[`be`\|`le`]       | decimal nibble                   | &#x2713; |
| `DBYT`             | `TYBD`             | [`d`]`byte`[`be`\|`le`]      | decimal byte                     | &#x2713; |
| `DWRD`             | `DRWD`             | [`d`]`short`[`be`\|`le`]     | decimal integer, 16-bit          | &#x2713; |
| `DLNG`             | `GNLD`             | [`d`]`int`[`be`\|`le`]       | decimal integer, 32-bit          | &#x2713; |
| `DLLG`             | `GLLD`             | [`d`]`long`[`be`\|`le`]      | decimal integer, 64-bit          | &#x2713; |
| `DI`_mn_           | _nm_`ID`           | [`d`]`int`_mn_[`be`\|`le`]   | decimal integer                  | &#x2713; |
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
| `HI`_mn_           | _nm_`IH`           | `hint`_mn_[`be`\|`le`]       | hexadecimal integer              | &#x2713; |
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
| `OI`_mn_           | _nm_`IO`           | `oint`_mn_[`be`\|`le`]       | octal integer                    | &#x2713; |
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
| `BI`_mn_           | _nm_`IB`           | `bint`_mn_[`be`\|`le`]       | binary integer                   | &#x2713; |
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
| `AL`_mn_           | _nm_`LA`           | `align`_mn_[`be`\|`le`]      | align to word boundary           | &#x2713; |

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
| `FL`_mn_           | _nm_`LF`           | `fill`_mn_[`be`\|`le`]       | filler word                      | &#x2713; |

Filler fields are not visible in the editor. Filler bits or bytes are filled with zeroes.

### Boolean Types

| Type Constant (BE) | Type Constant (LE) | Type Keyword                 | Description                      | Packable |
| ------------------ | ------------------ | ---------------------------- | -------------------------------- | -------- |
| `BBIT`             | `TIBB`             | `bbit`[`be`\|`le`]           | boolean bit                      | &#x2713; |
| `BOOL`             | `LOOB`             | `bool`[`be`\|`le`]           | boolean word, 16-bit, true=$0100 | &#x2713; |
| `BL`_mn_           | _nm_`LB`           | `bool`_mn_[`be`\|`le`]       | boolean word, true=+1            | &#x2713; |
| `BN`_mn_           | _nm_`NB`           | `fbool`_mn_[`be`\|`le`]      | boolean word, true=-1            | &#x2713; |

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

| Type Constant (BE) | Type Constant (LE) | Type Keyword              | Description                                   | Packable |
| ------------------ | ------------------ | ------------------------- | --------------------------------------------- | -------- |
| `DIVL`             | `LVID`             | [`d`](`b`\|`l`)`eb128`    | decimal variable-length integer               | &#x2717; |
| `DSVL`             | `LVSD`             | [`d`]`s`(`b`\|`l`)`eb128` | decimal variable-length integer, signed       | &#x2717; |
| `DUVL`             | `LVUD`             | [`d`]`u`(`b`\|`l`)`eb128` | decimal variable-length integer, unsigned     | &#x2717; |
| `HIVL`             | `LVIH`             | `h`(`b`\|`l`)`eb128`      | hexadecimal variable-length integer           | &#x2717; |
| `HSVL`             | `LVSH`             | `hs`(`b`\|`l`)`eb128`     | hexadecimal variable-length integer, signed   | &#x2717; |
| `HUVL`             | `LVUH`             | `hu`(`b`\|`l`)`eb128`     | hexadecimal variable-length integer, unsigned | &#x2717; |
| `OIVL`             | `LVIO`             | `o`(`b`\|`l`)`eb128`      | octal variable-length integer                 | &#x2717; |
| `OSVL`             | `LVSO`             | `os`(`b`\|`l`)`eb128`     | octal variable-length integer, signed         | &#x2717; |
| `OUVL`             | `LVUO`             | `ou`(`b`\|`l`)`eb128`     | octal variable-length integer, unsigned       | &#x2717; |
| `BIVL`             | `LVIB`             | `b`(`b`\|`l`)`eb128`      | binary variable-length integer                | &#x2717; |
| `BSVL`             | `LVSB`             | `bs`(`b`\|`l`)`eb128`     | binary variable-length integer, signed        | &#x2717; |
| `BUVL`             | `LVUB`             | `bu`(`b`\|`l`)`eb128`     | binary variable-length integer, unsigned      | &#x2717; |
| `VLPD`             | `DPLV`             | `vlpd`[`be`\|`le`]        | variable-length packed decimal, unsigned      | &#x2717; |
| `VLFP`             | `PFLV`             | `vlfp`[`be`\|`le`]        | variable-length floating point                | &#x2717; |

Big-endian variable-length integers look like:

    1saaaaaa 1bbbbbbb ... 1yyyyyyy 0zzzzzzz = saaaaaabbbbbbb...yyyyyyyzzzzzzz

Little-endian variable-length integers look like:

    1zzzzzzz 1yyyyyyy ... 1bbbbbbb 0saaaaaa = saaaaaabbbbbbb...yyyyyyyzzzzzzz

Where `s` is the sign (for signed integers) or the largest place value (for unsigned integers).

Variable-length packed decimal integers encode two decimal digits per byte:

| Bit Pattern | Tens Digit | Ones Digit |
| ----------- | ---------- | ---------- |
| `abc0def`   | `0abc`     | `0def`     |
| `abc100f`   | `0abc`     | `100f`     |
| `dec101f`   | `100c`     | `0def`     |
| `10c111f`   | `100c`     | `100f`     |

Variable-length floating point numbers start with a single header byte:

| Bit Pattern | Value                                             |
| ----------- | ------------------------------------------------- |
| `s000abc0`  | (-1)<sup>`s`</sup> · `0abc.0`                     |
| `s000abc1`  | (-1)<sup>`s`</sup> · `0abc.m`                     |
| `s001abc0`  | (-1)<sup>`s`</sup> · `0abc.0` · 2<sup>+_n_</sup>  |
| `s001abc1`  | (-1)<sup>`s`</sup> · `0abc.m` · 2<sup>+_n_</sup>  |
| `s010abc0`  | (-1)<sup>`s`</sup> · `0abc.0` · 2<sup>-_n_</sup>  |
| `s010abc1`  | (-1)<sup>`s`</sup> · `0abc.m` · 2<sup>-_n_</sup>  |
| `s01100c0`  | (-1)<sup>`s`</sup> · `100c.0`                     |
| `s01100c1`  | (-1)<sup>`s`</sup> · `100c.m`                     |
| `s01101c0`  | (-1)<sup>`s`</sup> · `100c.0` · 2<sup>+_n_</sup>  |
| `s01101c1`  | (-1)<sup>`s`</sup> · `100c.m` · 2<sup>+_n_</sup>  |
| `s01110c0`  | (-1)<sup>`s`</sup> · `100c.0` · 2<sup>-_n_</sup>  |
| `s01110c1`  | (-1)<sup>`s`</sup> · `100c.m` · 2<sup>-_n_</sup>  |
| `s0111100`  | (-1)<sup>`s`</sup> · ∞                            |
| `s0111101`  | quiet NaN                                         |
| `s0111110`  | canonical NaN                                     |
| `s0111111`  | signaling NaN                                     |
| `s100abc0`  | (-1)<sup>`s`</sup> · `0abc.0`                     |
| `s100abc1`  | (-1)<sup>`s`</sup> · `0abc.m`                     |
| `s101abc0`  | (-1)<sup>`s`</sup> · `0abc.0` · 10<sup>+_n_</sup> |
| `s101abc1`  | (-1)<sup>`s`</sup> · `0abc.m` · 10<sup>+_n_</sup> |
| `s110abc0`  | (-1)<sup>`s`</sup> · `0abc.0` · 10<sup>-_n_</sup> |
| `s110abc1`  | (-1)<sup>`s`</sup> · `0abc.m` · 10<sup>-_n_</sup> |
| `s11100c0`  | (-1)<sup>`s`</sup> · `100c.0`                     |
| `s11100c1`  | (-1)<sup>`s`</sup> · `100c.m`                     |
| `s11101c0`  | (-1)<sup>`s`</sup> · `100c.0` · 10<sup>+_n_</sup> |
| `s11101c1`  | (-1)<sup>`s`</sup> · `100c.m` · 10<sup>+_n_</sup> |
| `s11110c0`  | (-1)<sup>`s`</sup> · `100c.0` · 10<sup>-_n_</sup> |
| `s11110c1`  | (-1)<sup>`s`</sup> · `100c.m` · 10<sup>-_n_</sup> |
| `s1111100`  | (-1)<sup>`s`</sup> · ∞                            |
| `s1111101`  | quiet NaN                                         |
| `s1111110`  | canonical NaN                                     |
| `s1111111`  | signaling NaN                                     |

If the value has an exponent, the header byte is followed by the exponent _n_ as an unsigned variable-length integer.

If the least significant bit is set, the header byte and exponent are followed by the fractional part of the mantissa `m` (or the payload of a quiet or signaling NaN) as an unsigned variable-length integer (for binary values) or as an unsigned variable-length packed decimal integer (for decimal values).

