# Wizard of Wor Game-Command Interpreter

The foreground program is organized as native Z80 handlers and threaded command streams. The interpreter selects attract or gameplay, reads handler addresses and inline operands, and supports nested streams using the Z80 hardware stack. Graphics, input, interrupts, diagnostics and board control are implemented in native routines; sound and speech have their own stream-processing engines.

## Execution Model

1. At `$0070`, the game selects an **IY-based command stream**: `LD IY,$0F70` for attract (`FD 21 70 0F`), or `LD IY,$10FD` for gameplay (`FD 21 FD 10`).
2. At `$007E`, the dispatcher forms a **native Z80 return-chain**, starting with:
   ```text
   $007E: 21 7E 00     LD HL,$007E
   $0081: E5           PUSH HL
   $0082: CD 75 08     CALL $0875  ; fetch native handler pointer from (IY)
   $0085: E5           PUSH HL
   $0086: DB 10        IN A,($10) ; service switch check follows
   $008A: C0           RET NZ     ; transfer to selected native handler
   ```
   The dispatcher pushes its own return address and then the handler address. Returning from the handler resumes the dispatcher. Diagnostic mode has an alternate exit.
3. At `$0875`, `FD 6E 00 FD 23 FD 66 00 FD 23 C9` loads a **little-endian 16-bit address from (IY)** into HL, increments IY by two, and returns. `$087F` fetches a byte; `$0886` fetches a word into DE. These routines consume handler-specific inline parameters.
4. At `$08A0`, `E1 CD 86 08 FD E5 D5 FD E1 E9` implements **nested streams** by saving the parent IY, fetching a new stream address, moving it into IY and resuming the dispatcher continuation; `$08AA` restores the parent stream.
5. The attract stream begins at `$0F70` with `07 08`, a native-handler pointer to `$0807`; the gameplay stream begins at `$10FD` with `2B 08`, a pointer to `$082B`. Following bytes mix other native handler addresses and immediate arguments, so blindly decoding every pair as a pointer is invalid.

These addresses and instruction sequences were checked against **the supplied ROM bytes** and the checked-in `src/wow_disassembly.asm`. The source's `dispatch`, `Stream_Fetch_Word_HL`, `Stream_Fetch_Byte_A`, `Enter_Nested_Command_Stream`, `Leave_Nested_Command_Stream`, `ATTRACT_COMMAND_STREAM` and `GAME_COMMAND_STREAM` labels agree with the binary.

## DNA Software Lineage

The IY stream pointer, native handler addresses and hardware-stack continuations form the game's own command ABI. This differs from the recovered TERSE execution conventions in Sea Wolf II, Gorf and Robby Roto. The original ROMs support this classification: the reset-vector region at `$0008` contains `3E 2C` (`LD A,$2C`), and the high-ROM entry table at `$8000` exposes native sound and speech service routines. The [ROM inventory](ROM-ARCHIVE-INVENTORY.md) records the expanded dictionary scan.

Bob Ogdon recalled working on the arcade game and adapting it to the home system in his [Atari Archive interview](https://www.atariarchive.org/an-interview-with-bob-ogdon/). Tom McHugh also recalled programming the arcade game and its variations in his [2018 interview](https://thehistoryofhowweplay.wordpress.com/2018/04/03/interview-tom-mchugh/). These accounts establish their involvement, but do not identify who designed the command interpreter or establish the original development toolchain. The runtime classification is based on the surviving ROMs and reconstructed source.

## Attract Command Stream

The complete `$0F70–$10FC` stream (397 bytes, 85 commands) is now expressed as handler words and typed operands in the source. All in-range branch and timer-resume targets land on decoded command boundaries. The original bytes were checked by a source-level operand decode/re-encode; a zmac build and ROM hash regression are still required.

| Handler | Address | Inline operands |
| --- | --- | --- |
| `Stream_Print_Buffer_With_Orientation` | `$0781` | byte, word, word |
| `Stream_Print_Explicit_Text` | `$07CA` | word, byte, word, word, byte |
| `Stream_Print_Localized_At_Address` | `$07D9` | byte, word, word, byte |
| `Stream_Print_Localized_Row` | `$07E4` | byte, byte, byte, byte |
| `Stream_Write_Byte` | `$0807` | byte, word |
| `Stream_Write_Word` | `$080C` | word, word |
| `Stream_Jump_If_Zero` | `$0820` | word, word |
| `Stream_Jump_If_Nonzero` | `$082B` | word, word |
| `Stream_Jump_If_Immediate_GE_Byte` | `$0836` | byte, word, word |
| `Stream_Jump_If_System_Input_Mask` | `$0842` | byte, word |
| `Stream_Start_Timer_Group_2` | `$084F` | byte |
| `Stream_Start_Timer_Group_1` | `$085A` | byte, word |
| `Stream_Jump` | `$0868` | word |
| `Enter_Nested_Command_Stream` | `$08A0` | word |
| `Fetch_Sound_Request_From_Stream` | `$16EC` | byte |
| `Stream_Request_Randomized_Speech` | `$1752` | byte, byte |

All words are little-endian. A handler may redirect IY instead of advancing to the next command; nested streams save the parent IY. Numeric native handler addresses in the listing are retained until their roles are established. The initial attract path clears the mode-specific state at `$D349`, reads the attract-sound and starting-lives DIP settings, saves persistent state and enters the nested stream at `$15FE`. The credit-check and prompt loops use branches on `Credits`, `Free_Play_Enabled` and `Game_Mode`. At `$10D4`, the stream posts sound request `$08` (R1.B3) before entering `$1523`; the event name remains to be established.

## Gameplay and Shared Command Streams

The range `$10FD–$161D` is now decoded into 284 handler records (1313 bytes), including gameplay, Worluk result processing and shared nested sequences. All branch and nested targets inside the range align with decoded handler boundaries. The three additional operand formats are:

| Handler | Address | Operands |
| --- | --- | --- |
| `Stream_Print_Text_At_Address` | `$07B9` | source word, count byte, destination word, attribute byte |
| `Stream_Jump_If_Byte_Not_Equal` | `$0816` | immediate byte, test word, target word |
| `Stream_Draw_Enlarged_Text` | `$08E0` | count byte, pixel value byte, source word, two destination words |

The Worluk result path at `$128B` branches on the special actor color state. The kill path seeds the foreground flash and starts the five-second timer; the escape path skips that flash and starts the background cycle. The shared sequence at `$1523` is entered from attract and gameplay. Numeric handler words remain where semantic naming is incomplete. Source-level operand round-trip and target-boundary checks passed; build and ROM hash comparison remain required.

## Native Command Handlers

The command streams now name additional native entry points based on their instruction bodies and existing source labels. The repeat-service handler at `$1F61` subtracts two from IY before enabling interrupts and servicing the game; ordinary return therefore dispatches the same command again unless a native path advances or replaces IY. This is the main execution bridge from scripted sequencing to actor and timer processing.

| Address | Handler |
| --- | --- |
| `$161E` | `Initialize_Dungeon_Actors` |
| `$1642` | `Check_Bonus_Life_Threshold` |
| `$1675` | `Reset_Maze_Selection_When_Exhausted` |
| `$16A3` | `Transfer_Dungeon_State_Byte` |
| `$16AC` | `Adjust_Credit_From_Settings` |
| `$16D2` | `Read_Free_Play_DIP` |
| `$16DE` | `Poll_Combined_Player_Inputs` |
| `$16F8` | `Set_Alternate_Cabinet_Text_Offset` |
| `$171F` | `Format_Dungeon_For_Display` |
| `$1763` | `Configure_Cabinet_Interrupt_State` |
| `$1779` | `Clear_Protected_Init_Counter` |
| `$179E` | `Clear_Extended_Game_State` |
| `$17AA` | `Draw_Maze_With_Portal_Gates` |
| `$182F` | `Draw_Fixed_Maze_Boundaries` |
| `$18D5` | `Draw_Radar_Grid` |
| `$198F` | `Draw_Copyright_At_Record_Positions` |
| `$1994` | `Draw_Coin_Prompt_At_Record_Positions` |
| `$19D4` | `Draw_Stored_Score_Tables` |
| `$1A79` | `Load_And_Expand_Selected_Maze` |
| `$1CCE` | `Draw_Player_Lives` |
| `$1E2F` | `Initialize_Primary_Life_Display` |
| `$1F24` | `Draw_Right_Status_Block` |
| `$1F50` | `Draw_Left_Status_Block` |
| `$1F61` | `Repeat_Game_Service_Command` |
| `$29B3` | `Initialize_Dungeon_Enemy_Records` |
| `$2D42` | `Select_Next_Maze_Index` |

The remaining numeric handlers retain their addresses until their responsibilities are established. Newly named entries preserve the existing instructions and command operands; assembly/hash validation is still required.

## Interrupt and Foreground Scheduling

The main frame interrupt alternates masks `$05` and `$0A` into `Actor_Service_Request_Bits` (`$D1C3`). Bits 0/1 schedule the two player records; bits 2/3 schedule odd/even enemy records respectively. The foreground repeat handler consumes those bits, services timer events, coin events and direction inputs, and runs periodic game work when `$D1E0` counts down to zero. It reloads that countdown with four.

| RAM | Purpose |
| --- | --- |
| `$D040` | Pending one-second timer expiration bits |
| `$D041` | Pending frame timer expiration bits |
| `$D050` | Timer 2 stream-resume inhibit |
| `$D051–$D052` | Timer 1 saved stream continuation |
| `$D053` | Timer 1 stream-resume inhibit |
| `$D1C3` | Actor service request bits |
| `$D1DB` | Gameplay processing gate |
| `$D1E0` | Periodic game-work countdown |

The timer collector shifts expiration carries into its accumulator in scan order, so the final timer is bit 0. Timer group 1 uses six counters at `$D042–$D047`; group 2 uses eight at `$D048–$D04F`. Timer 1 expiration can restore IY from the saved continuation; timer 2 expiration can advance IY by two bytes. A pending coin event can redirect IY to `$1052` and inhibit both resume paths. This ties foreground script progression to interrupt-driven timing without changing the interpreter dispatcher.

The source now names the scheduler, timer handlers, input services, enemy direction and animation entries, score/status refresh and game-over check. Actor field bit meanings remain subject to further analysis.

## Actor Records and Movement

Player records have a `$20`-byte stride; enemy records have a `$26`-byte stride. The enemy selectors use `$D06E` plus `index * $26` for one-based indices 1–6. IX selects the current actor; routines that temporarily use IY as an enemy pointer preserve the command-stream pointer on the stack.

| Offset | Established role |
| --- | --- |
| `$00` | Actor flags: bit 7 active, bit 3 death/animation state, bit 4 entry movement |
| `$01` | Direction/control state; low nibble receives requested directions |
| `$02` | Actor type/state value, initialized from D |
| `$03` | Animation countdown |
| `$04` | X coordinate |
| `$05` | Animation steps remaining |
| `$06` | Y coordinate |
| `$07` | Facing/frame state |
| `$08` | Secondary state; bit 7 gates animation/movement |
| `$13` | Projectile flags |
| `$1D` | Pending death initialization |
| `$23–$25` | Enemy-specific delay and saved type/state fields |

The player/enemy proximity check at `$2144` tests both coordinate deltas against a 14-unit window. Enemy spawn selection uses 24-unit grid coordinates and rejects positions near both players. The entry movement handler at `$30DD` moves an actor vertically and then updates its life display. The exact remaining bit meanings require further evidence.

## Assembler Compatibility

The zmac 1.3 item-table overflow reported after pass 4 is addressed by removing 100 redundant, internally unreferenced legacy address aliases that immediately follow semantic labels. Their original addresses remain in comments. This pass adds no assembler symbols: the actor routine names replace existing labels. A build with the repository's zmac 1.3 is required to confirm the fix.

## Projectile and Collision Pipeline

The interrupt updates projectile display records at actor offset `$13`. Bit 7 indicates an active projectile, bit 6 tracks a previously drawn image, bit 5 records a collision from the Magic intercept register, and bit 3 requests removal. The foreground consumes the collision bit and tests eligible actors against the projectile coordinates. Player firing checks a rising bit-5 input transition and the active-projectile flag before launching. Enemy firing and visibility use the same maze corridor walkers, with strides `+1`, `-1`, `+11`, `-11` and opening masks `$08`, `$04`, `$02`, `$01` respectively.

| Actor offset | Projectile field |
| --- | --- |
| `$13` | Flags and direction/class bits |
| `$14` | X step |
| `$15` | X position |
| `$16` | Y step |
| `$17` | Y position |
| `$18–$19` | Saved video address |

At `$0D2C` and `$0D3C` are two 16-byte directional hitbox tables. `Fetch_Directional_Hitbox` selects four bytes by target facing and loads C, B, E and D. These were previously expressed as Z80 instructions; they are now explicit data bytes. The radar update erases each old marker, maps coordinates to radar locations and draws four scanlines using the 80-byte framebuffer stride. The source names the corresponding projectile, collision, corridor and radar entry points without growing the assembler symbol table.

## Enemy Behavior and Dungeon Progression

Enemy direction selection compares the target player's X/Y coordinates to the enemy and sets a requested horizontal/vertical direction pair. The random direction-change delay is masked by `$FF`, `$7F`, `$3F` or `$1F` as the actor speed/state crosses `$10`, `$20` and `$40`. A separate seven-second service doubles eligible enemy speeds up to a dungeon-dependent ceiling; the first five dungeon escalation thresholds at `$2882` are `05 06 04 03 02`. This five-byte table was previously rendered as Z80 instructions.

Enemy firing requires an active eligible enemy, no active projectile, a suitable player target, alignment, and a clear maze corridor. Visibility uses the shared corridor scan and actor class bits; the radar maintains the location of enemies independently of their display visibility.

The dungeon completion service at `$2C15` waits for all six enemy slots to become inactive. For an eligible noninitial dungeon it initializes the Worluk, posts the entry sound and directs IY to `$121D`. Following the special encounter it evaluates Wizard eligibility using dungeon number, lives, state gates and random values. The final dungeon transition waits for player projectiles and death animations to clear, disables gameplay, arms timer 2 and selects the next maze. The game-over service independently checks the remaining lives and active player records.

## Research Checkpoint

Passes 1–7 reconstruct the foreground command streams, their native handlers, interrupt scheduling, timer continuations, actor records, movement, projectile collision, radar, enemy behavior and dungeon progression. The assembler symbol count is unchanged in the final pass. Remaining work is selective: precise meanings of unclassified actor bits and RAM fields, unresolved sound events, remaining raw native labels, and runtime traces of unusual encounter paths. These are not prerequisites for the present structural reconstruction. Pass 6 was reported build PASS; pass 7 requires the final build and ROM identity check.

## Further Analysis

Resolve the remaining numeric native handlers and annotate the reconstructed command sequences with their gameplay responsibilities. Compare the resulting execution contract with the recovered DNA TERSE interpreters. The present analysis is static and source-correlated; a full reachability analysis and runtime trace remain future work.

## Related Documentation

- [ROM Archive Inventory](ROM-ARCHIVE-INVENTORY.md)
- [Sound Map](SOUND_MAP.md)
- [Speech Map](SPEECH_MAP.md)
