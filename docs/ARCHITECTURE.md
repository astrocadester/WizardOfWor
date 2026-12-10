# Wizard of Wor Software Architecture

Wizard of Wor uses a threaded command interpreter to sequence the attract mode and gameplay. Its command streams select native Z80 routines that initialize dungeons, draw displays, process timed events and control special encounters. An interrupt-driven engine handles real-time actor movement, projectiles and collision detection.

![Software architecture](../images/wow-architecture.svg)

*Wizard of Wor Software Architecture*

## Command Interpreter

The interpreter uses IY as its instruction pointer. Each command begins with a little-endian 16-bit native routine address, followed by any operands required by that routine.

| Program | ROM Range | Bytes | Commands |
| --- | --- | ---: | ---: |
| Attract | `$0F70–$10FC` | 397 | 85 |
| Gameplay and shared sequences | `$10FD–$161D` | 1,313 | 284 |
| Total | | 1,710 | 369 |

### Dispatch

At `$0070`, the game selects the attract or gameplay entry address. The dispatcher at `$007E` pushes its own address, fetches the next handler address and pushes that address onto the Z80 stack. A conditional return transfers control to the handler.

```asm
dispatch:
    ld      hl,dispatch
    push    hl
    call    Stream_Fetch_Word_HL
    push    hl
    in      a,(COINPORT)
    bit     3,a
    ret     nz
```

This is the normal dispatch path; the service switch provides an alternate diagnostic path. When a handler returns normally, the dispatcher executes again.

![Interpreter dispatch](../images/wow-dispatch.svg)

*Command Dispatch and Return Chain*

The fetch routine advances IY past the handler word. The handler then consumes its own operands using the same stream pointer.

```asm
Stream_Fetch_Word_HL:
    ld      l,(iy+$00)
    inc     iy
    ld      h,(iy+$00)
    inc     iy
    ret
```

### Nested Commands

A nested stream behaves like a subroutine in the command language. The entry routine removes the dispatcher continuation from the stack, fetches the nested address, saves the parent IY and activates the nested stream. The exit routine restores the parent IY.

```asm
Enter_Nested_Command_Stream:
    pop     hl
    call    Stream_Fetch_Word_DE
    push    iy
    push    de
    pop     iy
    jp      (hl)

Leave_Nested_Command_Stream:
    pop     hl
    pop     iy
    jp      (hl)
```

These routines allow attract and gameplay programs to share sequences, including the initialization stream at `$15FE` and the sequence at `$1523`.

## Game Programs

### Attract Mode

The attract program initializes game state, reads the cabinet settings, draws the radar and displays the game instructions. Branches on credits, free play and game mode control the prompts and transition to active play.

The following excerpt is the actual beginning of the attract stream, with address comments omitted for readability.

```asm
ATTRACT_COMMAND_STREAM:
    DW      Stream_Write_Byte
    DB      $00
    DW      $D349

    DW      Read_Attract_Sound_DIP
    DW      Read_Starting_Lives_DIP
    DW      Save_Persistent_Game_State

    DW      Enter_Nested_Command_Stream
    DW      $15FE

    DW      Stream_Write_Word
    DW      $0000
    DW      P1_Lives

    DW      Draw_Radar_Grid
```

The first command writes a byte to RAM. The next three commands invoke native routines without inline operands. The nested command invokes the shared initialization sequence before the attract program clears the two adjacent life counters and draws the radar.

### Gameplay

The gameplay stream manages dungeon presentation, bonus lives, timed transitions, special encounters and game-over sequences.

```asm
GAME_COMMAND_STREAM:
    DW      Stream_Jump_If_Nonzero
    DW      $D1D9
    DW      Game_Stream_12CD

    DW      Reset_Maze_Selection_When_Exhausted
    DW      Save_Persistent_Game_State
    DW      Transfer_Dungeon_State_Byte
```

Unlike a conventional sequence of Z80 CALL instructions, these programs consist of data words and inline operands. They describe the order of game operations while leaving their implementation to native handlers.

### Real-Time Gameplay

The stream can remain at a command while the native engine processes actors and events. The repeat-service handler at `$1F61` rewinds IY by two bytes, so an ordinary return causes the dispatcher to execute the same command again.

```asm
Repeat_Game_Service_Command:
    dec     iy
    dec     iy
    ei
    call    Dispatch_Expired_Timers
    call    Process_Pending_Coin_Event
    call    Apply_Player_Direction_Inputs
    ; Actor processing follows
```

Timer handlers and game-state transitions advance or replace IY to resume the command program at the appropriate stage.

## Interrupts and Timers

The frame interrupt alternates between two actor-processing phases. Each phase posts a mask into the actor service request byte at `$D1C3`. The foreground engine consumes the pending bits, allowing interrupt-driven timing and foreground game logic to remain separate.

![Actor scheduling](../images/wow-scheduling.svg)

*Alternating Frame Service*

The foreground also runs periodic game work when the countdown at `$D1E0` reaches zero. This counter reloads with four.

### Timer Groups

| Group | Counters | RAM | Timing |
| --- | ---: | --- | --- |
| 1 | 6 | `$D042–$D047` | One-second ticks |
| 2 | 8 | `$D048–$D04F` | Frame ticks |

When a counter expires, the interrupt service posts an event bit. The foreground consumes these events to perform timed operations. The expiration collector shifts each carry into an accumulator; the final counter corresponds to bit 0.

The two stream timer commands provide different continuation mechanisms.

| Command | Continuation |
| --- | --- |
| `Stream_Start_Timer_Group_1` | Save a stream address and restore IY there on expiration. |
| `Stream_Start_Timer_Group_2` | Advance IY past the repeat-service command on expiration. |

For example, this excerpt from the gameplay stream at `$112E` starts a frame timer and waits in the native service command:

```asm
    DW      Stream_Start_Timer_Group_2
    DB      $78
    DW      Repeat_Game_Service_Command
```

A pending coin event can redirect IY to the attract continuation at `$1052` and inhibit both timer-resume paths.

## Actor Engine

The game maintains two player records and six enemy records in work RAM. IX selects the actor being processed. Routines that use IY for a second actor preserve the command-stream pointer on the hardware stack.

![Actor records](../images/wow-actor-records.svg)

*Actor Record Organization*

| Actor | Start | Size |
| --- | --- | ---: |
| Player 1 | `$D054` | 32 |
| Player 2 | `$D074` | 32 |
| Enemy 1 | `$D094` | 38 |
| Enemy 2 | `$D0BA` | 38 |
| Enemy 3 | `$D0E0` | 38 |
| Enemy 4 | `$D106` | 38 |
| Enemy 5 | `$D12C` | 38 |
| Enemy 6 | `$D152` | 38 |

Enemy selection uses `$D06E + index × $26`, with indices 1–6. The common record holds actor flags, position, direction, animation state and a projectile record. Enemies have additional radar and behavior fields.

### Movement and Animation

Player input supplies requested direction bits. The movement engine evaluates these requests against the expanded maze and updates actor position and display state. Enemy direction selection uses the same movement engine.

The proximity routine at `$2144` compares both coordinate deltas against a 14-unit window, then selects death or position correction as appropriate. Random enemy spawn locations use a 24-unit grid and reject positions close to either player.

The animation service at `$2633` updates animation counters and selects frame pointers. A pending death flag invokes the death handler before the animation proceeds.

## Projectiles and Collision

Every actor contains its own projectile record. A player fires on a rising bit-5 input transition when the actor is eligible and has no active projectile. Enemies use target alignment and maze corridor checks to qualify a shot.

The interrupt service moves the projectile, erases its previous image and draws its new pattern through Magic RAM. A Magic intercept event sets the projectile collision flag. The foreground tests eligible actors against the recorded projectile position and applies the appropriate hit or death state.

| Projectile Flag | Meaning |
| --- | --- |
| Bit 7 | Active |
| Bit 6 | Previous image drawn |
| Bit 5 | Collision detected |
| Bit 3 | Removal requested |

Two directional hitbox tables at `$0D2C` and `$0D3C` each contain four sets of four bounds. The routine at `$0D18` selects a set using the target facing bits and loads the bounds into C, B, E and D.

### Maze Corridors

The same corridor walkers support projectile launch, enemy firing and visibility tests.

| Direction | Entry | Cell Stride | Opening Mask |
| --- | --- | ---: | --- |
| Positive X | `$2463` | +1 | `$08` |
| Negative X | `$246D` | −1 | `$04` |
| Positive Y | `$2477` | +11 | `$02` |
| Negative Y | `$2481` | −11 | `$01` |

The walkers count successive open cell links until they reach a closed wall.

## Enemy Behavior

Enemy pursuit compares the target player's coordinates with the enemy's position and requests one horizontal and one vertical direction. The native movement routine resolves these requests against the maze.

Direction changes become more frequent as the actor speed/state increases.

| Speed/State | Random Delay Mask |
| --- | --- |
| Below `$10` | `$FF` |
| `$10–$1F` | `$7F` |
| `$20–$3F` | `$3F` |
| `$40` and above | `$1F` |

A separate seven-second timer service increases eligible enemy speeds, subject to a dungeon-dependent ceiling. The first five escalation thresholds are stored at `$2882`:

```asm
Enemy_Speed_Escalation_Thresholds:
    DB      $05,$06,$04,$03,$02
```

Visibility depends on actor class and corridor alignment. The radar independently tracks enemies: its service erases the previous marker, maps the actor coordinates to a radar address and draws four scanlines using the 80-byte video stride.

## Dungeon Progression

![Dungeon progression](../images/wow-dungeon-progression.svg)

*Dungeon Progression and Special Encounters*

The completion service at `$2C15` checks all six enemy slots. Once they are inactive, the game evaluates whether to introduce Worluk, schedule a Wizard encounter or proceed to the next dungeon.

For an eligible noninitial dungeon, the service initializes Worluk, posts its entry sound and redirects IY to `$121D`. The result sequence at `$128B` distinguishes a kill from an escape: the kill path flashes the foreground and starts a five-second timer; the escape path skips the foreground flash and starts the background cycle.

The Wizard decision considers dungeon number, remaining lives, state gates and random values. The final dungeon transition waits for player projectiles and death animations to clear, disables gameplay, arms timer 2 and selects the next maze. The game-over service separately checks active player records and reserve lives.

## Technical Reference

### Command Encoding

Every command starts with a two-byte handler address. In the following table, **B** is a byte and **W** is a little-endian word. Operand names describe their role, not Z80 register assignments.

| Address | Command | Inline Operands |
| --- | --- | --- |
| `$0781` | `Stream_Print_Buffer_With_Orientation` | count B, display pair W/W |
| `$07B9` | `Stream_Print_Text_At_Address` | text W, count B, destination W, attribute B |
| `$07CA` | `Stream_Print_Explicit_Text` | text W, count B, display pair W/W, attribute B |
| `$07D9` | `Stream_Print_Localized_At_Address` | record B, display pair W/W, attribute B |
| `$07E4` | `Stream_Print_Localized_Row` | record B, row pair B/B, attribute B |
| `$0807` | `Stream_Write_Byte` | value B, destination W |
| `$080C` | `Stream_Write_Word` | value W, destination W |
| `$0816` | `Stream_Jump_If_Byte_Not_Equal` | value B, test address W, target W |
| `$0820` | `Stream_Jump_If_Zero` | test address W, target W |
| `$082B` | `Stream_Jump_If_Nonzero` | test address W, target W |
| `$0836` | `Stream_Jump_If_Immediate_GE_Byte` | value B, test address W, target W |
| `$0842` | `Stream_Jump_If_System_Input_Mask` | mask B, target W |
| `$084F` | `Stream_Start_Timer_Group_2` | frame count B |
| `$085A` | `Stream_Start_Timer_Group_1` | seconds B, target W |
| `$0868` | `Stream_Jump` | target W |
| `$08A0` | `Enter_Nested_Command_Stream` | target W |
| `$08AA` | `Leave_Nested_Command_Stream` | — |
| `$08E0` | `Stream_Draw_Enlarged_Text` | count B, pixel value B, text W, display pair W/W |
| `$16EC` | `Fetch_Sound_Request_From_Stream` | request B |
| `$1752` | `Stream_Request_Randomized_Speech` | base phrase B, random mask B |

### Interpreter and Scheduler RAM

| Address | Purpose |
| --- | --- |
| `$D040` | One-second timer event bits |
| `$D041` | Frame timer event bits |
| `$D050` | Timer 2 continuation inhibit |
| `$D051–$D052` | Timer 1 saved continuation |
| `$D053` | Timer 1 continuation inhibit |
| `$D1C3` | Actor service request bits |
| `$D1DB` | Gameplay processing gate |
| `$D1E0` | Periodic game-work countdown |

### Actor Fields

| Offset | Purpose |
| --- | --- |
| `$00` | Flags: bit 7 active, bit 3 death/animation, bit 4 entry movement |
| `$01` | Direction/control; low nibble requested directions |
| `$02` | Actor speed/state value |
| `$03` | Animation countdown |
| `$04` | X coordinate |
| `$05` | Animation steps remaining |
| `$06` | Y coordinate |
| `$07` | Facing/frame state |
| `$08` | Secondary flags; bit 7 gates animation/movement |
| `$13` | Projectile flags |
| `$14` | Projectile X step |
| `$15` | Projectile X position |
| `$16` | Projectile Y step |
| `$17` | Projectile Y position |
| `$18–$19` | Previous projectile video address |
| `$1D` | Pending death initialization |
| `$20–$22` | Enemy radar state and address |
| `$23–$25` | Enemy direction delay, other delay and saved state |

### Native Entry Points

These are selected source entry points for navigating the implementation.

| Area | Address | Handler |
| --- | --- | --- |
| Initialization | `$161E` | `Initialize_Dungeon_Actors` |
| | `$1642` | `Check_Bonus_Life_Threshold` |
| | `$1675` | `Reset_Maze_Selection_When_Exhausted` |
| | `$16A3` | `Transfer_Dungeon_State_Byte` |
| | `$16AC` | `Adjust_Credit_From_Settings` |
| | `$16D2` | `Read_Free_Play_DIP` |
| | `$16DE` | `Poll_Combined_Player_Inputs` |
| | `$16F8` | `Set_Alternate_Cabinet_Text_Offset` |
| | `$1763` | `Configure_Cabinet_Interrupt_State` |
| | `$1779` | `Clear_Protected_Init_Counter` |
| | `$179E` | `Clear_Extended_Game_State` |
| Display | `$171F` | `Format_Dungeon_For_Display` |
| | `$17AA` | `Draw_Maze_With_Portal_Gates` |
| | `$182F` | `Draw_Fixed_Maze_Boundaries` |
| | `$18D5` | `Draw_Radar_Grid` |
| | `$198F` | `Draw_Copyright_At_Record_Positions` |
| | `$1994` | `Draw_Coin_Prompt_At_Record_Positions` |
| | `$19D4` | `Draw_Stored_Score_Tables` |
| | `$1CCE` | `Draw_Player_Lives` |
| | `$1E2F` | `Initialize_Primary_Life_Display` |
| | `$1F24` | `Draw_Right_Status_Block` |
| | `$1F50` | `Draw_Left_Status_Block` |
| Gameplay | `$1A79` | `Load_And_Expand_Selected_Maze` |
| | `$1F61` | `Repeat_Game_Service_Command` |
| | `$2081` | `Dispatch_Expired_Timers` |
| | `$2132` | `Check_Player_Against_Enemy_Actors` |
| | `$2342` | `Launch_Actor_Projectile` |
| | `$2740` | `Refresh_Enemy_Radar` |
| | `$29B3` | `Initialize_Dungeon_Enemy_Records` |
| | `$2C15` | `Service_Dungeon_Completion` |
| | `$2D42` | `Select_Next_Maze_Index` |
| | `$2D9A` | `Service_Actor_Movement` |

## Research Scope and References

The architecture is reconstructed from the surviving ROMs and [native source](../src/wow_disassembly.asm). The command streams and their internal target boundaries have been decoded; individual actor bits, some native handler roles and unusual encounter paths remain open to further analysis. Two sound requests can be localized to stream positions `$1153` (R1.B1) and `$10D4` (R1.B3); their precise event names remain unresolved.

Bob Ogdon and Tom McHugh describe their involvement in the original game in their [Atari Archive](https://www.atariarchive.org/an-interview-with-bob-ogdon/) and [2018](https://thehistoryofhowweplay.wordpress.com/2018/04/03/interview-tom-mchugh/) interviews, respectively. The surviving ROMs establish the command interpreter's execution model; the interviews do not establish its individual authorship.

- [ROM Archive Inventory](ROM-ARCHIVE-INVENTORY.md)
- [Sound Map](SOUND_MAP.md)
- [Speech Map](SPEECH_MAP.md)
