# Wizard of Wor

This project is a byte-exact reconstruction and reverse-engineering baseline for Wizard of Wor, released by Dave Nutting Associates (DNA) / Midway in 1980.

- Dave Nutting (Game Design)
- Bob Ogdon (Game Design and Development)
- Tom McHugh (Programming and Game Design)

![WoW marquee](images/wow-marquee.webp)

The game runs on DNA's Astrocade arcade hardware, Z80, Magic System Function Generator, pattern board, dual Astrocade sound generators and Votrax SC-01 speech synthesizer.

Wizard of Wor is DNA's only Z80-based commercial arcade game not developed in TERSE. Instead, a threaded command interpreter is used to control the attract mode and gameplay sequences.

## Project layout

| Path | Contents |
| --- | --- |
| `src/` | Native Z80 program, equates, German and Klingon X11 sources |
| `docs/` | docs, memory map |
| `roms/original/` | mame ROM sets |
| `images/` | Marquee and memory map |
| `build.sh`, `build.bat` | Linux and Windows ROM builds |

## Build

Linux:

```sh
./build.sh
```

Windows 10/11:

```bat
build.bat
```

Build the German set:

```sh
./build.sh --german
```
Build the experimental Klingon set:

```sh
./build.sh --klingon
```

The most recent German or Klingon build determines the contents of
`roms/wowg.zip`.

## Run in MAME

```sh
mame wow -window -rompath roms
```

```sh
mame wowg -rompath roms
```

## Memory map

![WoW Z80 CPU memory map](images/wow-memory-map.png)


## I/O ports and video hardware

Many port numbers are direction-sensitive. A read and a write at the same
numeric address can reach different hardware.

| Port | Direction | Function |
| ---: | --- | --- |
| `$00-$07` | OUT | Eight color registers, four for each side of the horizontal color boundary |
| `$08` | OUT / IN | Consumer/commercial video mode / intercept and collision status |
| `$09` | OUT | Horizontal color boundary and background control |
| `$0A` | OUT | Vertical blanking line; WoW programs 204 scanlines |
| `$0B` | OUT | Color-register block output |
| `$0C` | OUT | Magic/Function Generator control |
| `$0D` | OUT | Interrupt feedback and IM2 vector-low selection |
| `$0E` | OUT | Interrupt source and mode control |
| `$0F` | OUT | Scanline interrupt compare |
| `$10` | IN / OUT | System, coin, start, and service inputs / primary master oscillator |
| `$11` | IN / OUT | Player 2 or cocktail controls / primary Tone A |
| `$12` | IN / OUT | Player 1 controls and SC-01 ready on bit 7 / primary Tone B |
| `$13` | IN / OUT | DIP switches / primary Tone C |
| `$14-$17` | OUT | Primary vibrato, volume, and noise registers |
| `$15` | special IN form | Board control latch selected by the value in `A` |
| `$17` | special IN form | SC-01 command strobe, with the command supplied in `B` |
| `$18` | OUT | Primary eight-register sound block transfer |
| `$19` | OUT | Expand-mode color definition |
| `$50-$57` | OUT | Secondary sound-generator registers |
| `$58` | OUT | Secondary eight-register sound block transfer |
| `$5B` | OUT | Protected-RAM write enable; output `$A5` before each protected write |
| `$78-$7E` | OUT / status | Pattern-board source, destination, mode, width, height, and status registers |

The Magic register at `$0C` selects rotation, expansion, OR, XOR, horizontal
flop, and vertical flip behavior for writes through `$0000-$3FFF`. The pattern
board provides a second graphics path for rectangular copies and fills. It uses
ports `$78-$7E` for source, destination, mode, dimensions, and transfer state.

## Cabinet controls and language option

The program treats the cabinet inputs as active-low:

- ports `$11` and `$12`: four joystick directions plus left and right fire
  switches for player 2 and player 1 respectively
- port `$10` bits 0-2: three coin switches
- port `$10` bit 3: service/diagnostic switch
- port `$10` bit 4: slam/tilt switch
- port `$10` bits 5-6: one-player and two-player start buttons
- port `$13`: eight DIP switches, including Language on bit 3, starting lives on
  bit 4, bonus-life timing on bit 5, free play on bit 6, and attract sound on
  bit 7

The source also samples port `$10` bit 7 for cabinet-orientation-dependent text
placement. The diagnostic screen exercises both joysticks, both fire switches
per player, the starts, all three coin inputs, slam, and all eight DIP switches.

## Graphics

![WoW](images/wor-compo.gif)

## Sound architecture

Non-speech sound is synthesized in real time by the two Astrocade custom I/O
chips. The Z80 interprets ROM streams that update tone, volume, vibrato, noise,
wait, and modulation state; the periodic service then transfers an eight-byte
register image to the selected chip.

| Engine | Modulator slots | Engine record | Hardware ports |
| --- | ---: | ---: | ---: |
| Primary | `$D246-$D26F` | `$D270-$D281` | `$10-$18` |
| Secondary | `$D282-$D2AB` | `$D2AC-$D2BD` | `$50-$58` |

Each engine occupies 60 bytes: six 7-byte modulator slots followed by an
18-byte engine record. The record stores the block port, current stream
pointer, priority, hardware-register image, wait state, service guard, and
ready state. A shared routine services either engine by changing the `IY` base.

Gameplay posts sound events through four request bytes at `$D240-$D243`.
High-ROM entry `$8003` consumes requests and installs the selected streams;
entry `$8000` performs periodic sound and speech service. The complete opcode,
request, stream, producer, and RAM-field analysis is in
[`docs/SOUND_MAP.md`](docs/SOUND_MAP.md).

## Speech architecture

Speech uses a Votrax SC-01. The resident English data contains 79 fragment
records, IDs `$00-$4E`, and 80 phrase records, IDs `$00-$4F`. A phrase is a
short list of fragment IDs; each fragment is an encoded stream of SC-01
commands.

The playback path is:

1. Gameplay calls the high-ROM speech request entry at `$8009`.
2. `Queue_Speech_Request` resolves the phrase through the resident English
   tables or the selected X11 tables.
3. Fragment pointers are placed in the eight-record queue at `$D2BE-$D2CD`.
4. The periodic service polls SC-01 ready on port `$12` bit 7.
5. The next decoded phoneme command is strobed through the special port `$17`
   access.

Active playback state occupies `$D2CE-$D2D5`: phoneme pointer, remaining count,
inflection state, and queue write/read pointers. Encoded command bits 0-5 select
the phoneme, bit 6 passes through directly, and bit 7 participates in WoW's
differential inflection state.

The complete fragment and phrase inventories, queue validation, X11
requirements, and emulator regression notes are in
[`docs/SPEECH_MAP.md`](docs/SPEECH_MAP.md).

## Service diagnostics

The service path is part of the resident low-ROM program and verifies the board
in a hardware-aware order:

1. A stackless walking-bit test fills and checks all video RAM at
   `$4000-$7FFF`.
2. A three-pass static-RAM test covers the full physical 1 KB RAM device at
   `$D000-$D3FF`, including protected RAM.
3. A modulo-256 checksum checks the seven resident program ROMs. Foreign mode
   adds the X11 ROM; the loop skips video RAM and the empty X8 socket.
4. The switch screen reports player controls, both fire switches, starts, coin
   inputs, slam, and all DIP switches.
5. Pressing both start buttons advances to the crosshatch/alignment grid.

The high-ROM periodic service also contains an attract-mode service-switch
sound/input diagnostic. It drives both sound generators from live cabinet and
DIP input patterns while continuing to service the speech queue.


## References

- [Meet Bob Ogdon, the Man Behind the Wizard](https://ballyalley.com/articles_and_news/Inside%20Gaming%20-%20Meet%20Bob%20Ogdon/Bob%20Ogdon%20Interview%20%28May%201982%29%28Electronic%20Games%29.pdf) — Arnie Katz, Electronic Games, May 1982, pp. 44–45
- [Bob Ogdon interview](https://www.atariarchive.org/an-interview-with-bob-ogdon/) — arcade and home game development recollections
- [Tom McHugh interview](https://thehistoryofhowweplay.wordpress.com/2018/04/03/interview-tom-mchugh/) — game programming and design recollections
