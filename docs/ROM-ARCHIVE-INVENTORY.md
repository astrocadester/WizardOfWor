# Original ROM Archive Inventory

Canonical merged archive `roms/original/wow.zip`; archive SHA-1 `6ebe19542ea33b09fe909236013aa2f4b56d19a8`. All 8 local ZIP members decompressed and CRC32/size verified. SHA-1 calculated from original decompressed bytes (not independently compared to MAME driver in this pass). Expanded printable dictionary scan with masks $7F/$1F, any entry opcode, constant predecessor displacement, decreasing physical offsets. No build/MAME execution. Original bytes preserved.

| Member | CRC32 | SHA-1 | Sum mod 256 | Longest candidate chain |
|---|---|---|---|---:|
| wow.x1 | c1295786 | 1e4f30cc15537aed6603b4e664e6e60f4bccb5c5 | 00 | 4 |
| wow.x2 | 9be93215 | 0bc8ee6d8391104eb217b612f32856b105946682 | 6d | 0 |
| wow.x3 | 75e5a22e | 50a8ca11909ce49412c47de4da69e39a083ce5af | f4 | 3 |
| wow.x4 | ef28eb84 | d6318b3649fccafc2d0a05e5530e88819d299356 | 2e | 4 |
| wow.x5 | 16912c2b | faf9c96d99bc111c5f1618f6863f22fd9269027b | 62 | 3 |
| wow.x6 | 35797f82 | 376bba29e88c16d95438fa996913b76581df0937 | 9d | 3 |
| wow.x7 | ce404305 | a52c6c7b77842f25c79515460be6b7ed959b5edb | d4 | 4 |
| wowg/german.x11 | 16f84d73 | f426cfdedcd70b157d81b0031df5a65cacea5fb6 | 00 | 4 |

## Original Inputs

The November 7 audit used the seven-member `wow.zip` (SHA-256 `85b0180b49d13b1a16163a02271c2647054c7631e157ed96772f21f3cdcff0eb`) and the German-only `wowg(1).zip` (SHA-256 `280e0b7daf77df11055d145988f6724d1af928ba9261a091002143b021ede536`). The December 10 audit used the merged archive above. Each member is 4,096 bytes. X1–X4 map to `$0000–$3FFF`, X5–X7 to `$8000–$AFFF`, and German X11 to `$C000–$CFFF`. X8 is unpopulated.

## Preservation Findings

- X1 contains diagnostic text at offset `$03E7`; X4 contains attract instructions at `$014A` and subsequent offsets. German X11 contains localized instructions beginning at `$002E`.
- X7 contains the DNA title footer, `THE WIZARD OF WOR DNA`, and trailing bytes `04 22 81`. German X11 contains `GERMAN WIZARD DNA` and trailing bytes `04 30 81`. Footer date-like bytes are retained without assigning a confirmed meaning.
- Fill runs of `$FF`: X5 `$0719` (39 bytes), X6 `$07C2` (62), X7 `$0F41` (63), German X11 `$01D2` (46) and `$0F1E` (205).
- Candidate dictionary chains are short (at most four entries), with several overlapping known text. No coherent linked development dictionary or source-screen markers were identified. Printable names alone are not a runtime test.

## German X11 Resource Header

The header begins `8D CD 35 CE 10 20 30 40 70 50 00 D2 C1`. Speech fragment and phrase table pointers are `$CD8D` and `$CE35`; the alternate font pointer is `$C1D2`. X11 provides localized resources for the resident program. See [Speech Map](SPEECH_MAP.md).

The two audits were static examinations of supplied ROMs; no fresh runtime trace was performed. See [Game-Command Interpreter](INTERPRETER.md) for the execution architecture.
