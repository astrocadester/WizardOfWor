# Original MAME ROM audit — 2026-12-10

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

## Scan details

```json
[
  {
    "name": "wow.x1",
    "sha1": "1e4f30cc15537aed6603b4e664e6e60f4bccb5c5",
    "crc": "c1295786",
    "sum": "00",
    "chain": {
      "mask": 31,
      "base": "4a59",
      "len": 4,
      "names": [
        "LAMSW1SW2SW3SW4SW5S",
        "FRT_ERRORFIR",
        "UPDNLFRT_ERRORF",
        "S@NOU"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": [
      [
        "03e7",
        "*YES@NOUPDNLFRT_ERRORFIREMOVE@DIRPL1PL2COINSLAMSW1SW2SW3SW4SW5SW6SW7SW8SCREEN@RAM@OKSTATIC@RAM@OK@ST"
      ],
      [
        "051b",
        "800<~ff<~ff~<<~ff~>"
      ],
      [
        "053d",
        "<~fff~~ff|~ff|~ff~|<~f````f~<|~ffffff~|~~``||``~~~~``||````<~```nnf~<ffff~~ffff<<"
      ],
      [
        "059c",
        "ff~<ffn|xxlnff````````~~"
      ],
      [
        "05be",
        "ffv~~nffff<~ffffff~<|~ff~|````<~fffffnd:|~ff~|nfff<~f`|>"
      ],
      [
        "0604",
        "ffffffff~<fffff~<<"
      ]
    ]
  },
  {
    "name": "wow.x2",
    "sha1": "0bc8ee6d8391104eb217b612f32856b105946682",
    "crc": "9be93215",
    "sum": "6d",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "wow.x3",
    "sha1": "50a8ca11909ce49412c47de4da69e39a083ce5af",
    "crc": "75e5a22e",
    "sum": "f4",
    "chain": {
      "mask": 31,
      "base": "d8b4",
      "len": 3,
      "names": [
        "T",
        "W",
        "O"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "wow.x4",
    "sha1": "d6318b3649fccafc2d0a05e5530e88819d299356",
    "crc": "ef28eb84",
    "sum": "2e",
    "chain": {
      "mask": 31,
      "base": "3fcf",
      "len": 4,
      "names": [
        "E@MAZE@CORRID",
        "DITI",
        "UT",
        "s#r"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": [
      [
        "014a",
        "PRESS@ONE@PLAYER@BUTTON"
      ],
      [
        "0162",
        "PRESS@TWO@PLAYER@BUTTON"
      ],
      [
        "017d",
        "DEPOSIT@ADDITIONAL@COIN"
      ],
      [
        "0195",
        "FOR@TWO@PLAYER@GAME"
      ],
      [
        "01bd",
        "WAIT@FOR@INSTRUCTIONS"
      ],
      [
        "01d3",
        "INVISIBLE@MONSTERS@IN@THE@MAZE\"ARE@LOCATED@USING@THE@RADAR@SCREEN%MONSTERS@BECOME@VISIBLE@WHEN@ENTER"
      ],
      [
        "02ae",
        "OR@FOR@EXTRA@WORRIORSGODOUBLE@SCOREGAME@OVER[@1980@MIDWAY@MFG@CO\\]^DUNGEONBURWORGARWORTHORWORWORLUKW"
      ]
    ]
  },
  {
    "name": "wow.x5",
    "sha1": "faf9c96d99bc111c5f1618f6863f22fd9269027b",
    "crc": "16912c2b",
    "sum": "62",
    "chain": {
      "mask": 127,
      "base": "10bd",
      "len": 3,
      "names": [
        ")44",
        "!",
        "!"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [
      [
        "0719",
        39,
        "ff"
      ]
    ],
    "texts": []
  },
  {
    "name": "wow.x6",
    "sha1": "376bba29e88c16d95438fa996913b76581df0937",
    "crc": "35797f82",
    "sum": "9d",
    "chain": {
      "mask": 127,
      "base": "30d1",
      "len": 3,
      "names": [
        "%6",
        "'6",
        "$6"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [
      [
        "07c2",
        62,
        "ff"
      ]
    ],
    "texts": []
  },
  {
    "name": "wow.x7",
    "sha1": "a52c6c7b77842f25c79515460be6b7ed959b5edb",
    "crc": "ce404305",
    "sum": "d4",
    "chain": {
      "mask": 127,
      "base": "fecd",
      "len": 4,
      "names": [
        "U",
        "P",
        "U",
        "T"
      ]
    },
    "markers": [],
    "footers": [
      {
        "offset": "0ff9",
        "bytes": "ff ff 54 48 45 00 57 49 5a 41 52 44 00 4f 46 00 57 4f 52 00 44 4e 41 00 04 22 81"
      }
    ],
    "fills": [
      [
        "0f41",
        63,
        "ff"
      ]
    ],
    "texts": []
  },
  {
    "name": "wowg/german.x11",
    "sha1": "f426cfdedcd70b157d81b0031df5a65cacea5fb6",
    "crc": "16f84d73",
    "sum": "00",
    "chain": {
      "mask": 31,
      "base": "4524",
      "len": 4,
      "names": [
        "FEN@SIE@ZUSAETZLIC",
        "@SIE@1@SPIELER",
        "NI",
        "RGEBN"
      ]
    },
    "markers": [],
    "footers": [
      {
        "offset": "0ff9",
        "bytes": "ff ff ff ff ff ff 47 45 52 4d 41 4e 20 57 49 5a 41 52 44 00 44 4e 41 00 04 30 81"
      }
    ],
    "fills": [
      [
        "01d2",
        46,
        "ff"
      ],
      [
        "0f1e",
        205,
        "ff"
      ]
    ],
    "texts": [
      [
        "002e",
        "DRUECKEN@SIE@1@SPIELER@KNOPF"
      ],
      [
        "004b",
        "@DRUECKEN@SIE@2@SPIELER@KNOPF@"
      ],
      [
        "006f",
        "WERFEN@SIE@ZUSAETZLICHE@MUENZE"
      ],
      [
        "008e",
        "FUER@2@SPIELER@EIN"
      ],
      [
        "00b6",
        "WARTEN@SIE@AUF@ANWEISUNGEN UNSICHTBARE@MONSTER@IM@LABYRINTH&WERDEN@DURCH@RADARSTRAHLEN@LOKALISIERT$M"
      ],
      [
        "013e",
        "KORRIDOR@DES@SPIELERS@BETRETEN"
      ],
      [
        "018d",
        "WORLORD@LABYRINTH"
      ],
      [
        "01b7",
        "ODER@FUER@WEITERE@WORRIORS"
      ]
    ]
  }
]
```
