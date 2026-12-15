# Dragon Quest V (DS) – Monster Magnet

> [!WARNING]
> **Save states made before patching are not compatible and will crash the game.** Load your
> in-game save (.sav/.srm) instead. To keep progress from an old save state: load it on the
> unpatched ROM, save at a church, then switch to the patched ROM.

Fan patch that adds the **Monster Magnet** accessory (モンスターブローチ) from the smartphone version of
Dragon Quest V to the Nintendo DS game. It works with the USA, Europe and Japan releases.

| Casino prize list | Magnet equipped |
|---|---|
| ![Casino](screenshots/casino_EN.png) | ![Equipped](screenshots/equipado_EN.png) |

## Features

- Accessory, Hero only, Defence +5.
- While the Hero has it equipped, monsters are more likely to ask to join after battle. It uses
  the official smartphone recruit table (see below).
- Exchange it for 20,000 tokens at every casino. The prize list now has 7 entries, like the
  smartphone version:
  Elfin elixir 300, Yggdrasil leaf 1000, Kamikazee bracer 5000, Falcon knife earrings 10000,
  **Monster magnet 20000**, Metal king sword 50000, Gringham whip 250000.
- Its icon is the Restless Heart icon from Dragon Quest VI DS.
- It is a new item (ID 0x108). No existing item was removed or replaced, and old saves keep working.
- The item name and description are translated into every language of each release: English,
  Spanish, French, German, Italian and Japanese.

Notes:
- The magnet can be worn together with the Hero's other accessories. The effect does not stack:
  the game only checks whether the Hero has a Monster Magnet equipped, so extra magnets do nothing.
- The Hero only needs to have it equipped when the battle ends. He does not need to land the final
  blow, and he does not need to be alive or in the front line.
- USA and EUR saves are compatible: rename the save file to match the ROM name.
- **Don't load save states made before patching**: the game will freeze. Load your in-game save
  (.sav/.srm) instead. Tip: load the old save state on the unpatched ROM, save at a church, then
  switch to the patched ROM.

## Download and patching

Download the patches from [Releases](../../releases) or from the `patches` folder. Apply the right
patch to a clean ROM with [xdelta3](https://github.com/jmacd/xdelta-gpl/releases), Delta Patcher or
the [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) site. No ROMs are provided.

| Patch | ROM (No-Intro) | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|
| `DQ5_Monster_Magnet_USA.xdelta` | Dragon Quest V - Hand of the Heavenly Bride (USA) (En,Fr,Es).nds | 6F455159 | a4fa4d54864b14829cdbe2fb53b2bb94 | 0f11ff6fcd9ef150c620a5fe071b30f80a7a2e40 |
| `DQ5_Monster_Magnet_EUR.xdelta` | Dragon Quest - The Hand of the Heavenly Bride (Europe) (En,Fr,De,Es,It).nds | 214C3931 | 87215d7ddf71304f80afbbfd7b8a8455 | 2b9c82283776026d931075de8b87994cd0ee948e |
| `DQ5_Monster_Magnet_JPN.xdelta` | Dragon Quest V - Tenkuu no Hanayome (Japan).nds | 6EA97058 | 18b7954bb3e57b228fffbf3d1ad7c95c | eae1149b515829863bed646cb08526786c6b8d5b |

All three clean ROMs are 134,217,728 bytes. The patched ROMs are trimmed.

## Recruit table

The chance depends on the monster's recruit rank (1–7) and on how many of that monster you already
have (1st, 2nd, 3rd). Rank 8 always joins and rank 0 never joins.

| Rank | Normal (1st / 2nd / 3rd) | With Monster Magnet |
|---|---|---|
| 1 | 1/256, 1/1024, 1/1024 | 1/64, 1/256, 1/256 |
| 2 | 1/64, 1/128, 1/256 | 1/32, 1/64, 1/64 |
| 3 | 1/32, 1/64, 1/128 | 1/16, 1/32, 1/64 |
| 4 | 1/16, 1/64, 1/64 | 1/4, 1/32, 1/32 |
| 5 | 1/4, 1/64, 1/64 | 1/2, 1/32, 1/32 |
| 6 | 1/2, 1/64, 1/64 | 1/2, 1/32, 1/32 |
| 7 | 1/2, 1/32, 1/16 | unchanged |

## Technical details

- New item ID: 264 (0x108). The original game uses IDs 1–263.
- Changed files: `dq5ds_item_list.dat`, `dq5ds_apprise_item.dat`, `dq5ds_shop_data_2.dat`,
  `dq5ds_shop_data_3.dat`, `MENULIST/<lang>/b1000000.mpt`, `MESS5/<lang>/b0836000.mpt`,
  `G2D/ICON/item32.mpt` and `item32.mptp`, `arm9.bin`, overlays 0, 19 and 27, and the overlay table.

| Code change (RAM addresses) | USA / EUR | JPN |
|---|---|---|
| Recruit roll rewritten (ov0) | 0x02129B08 | 0x021274A0 |
| Casino categories 6 → 7 entries (arm9) | 0x0203154C | 0x02030D64 |
| Item getter: item 0 read from a zero block (arm9) | 0x02022928 | 0x02022608 |
| Item cache starts at record 1 (arm9) | 0x02035B8C | 0x020352F4 |
| Prize window struct moved, 7-row touch table (ov27) | 0x0218AD40 / 0x0218AD80 | 0x02188740 / 0x02188780 |
| Prize list 7 rows, pitch 24 → 21 px (ov19) | 0x0217D69A, 0x0217D6A8, 0x02179344 | 0x0217B0E6, 0x0217B0F4, 0x02176DEC |

**How the rank change works:** the original routine picks the chance with a switch on rank and
recruit count. The new routine reads the same chances from a table of power-of-two denominators.
If the Hero has item 0x108 equipped and the rank is 1–6, it reads a second table with the
smartphone chances instead.

## How it was made

* New item 0x108 added to the item, appraisal and casino prize tables of the USA ROM. Name and
  description were written into the game's own text files for every language.
* Icon: the Restless Heart graphic, taken from Dragon Quest VI DS (same ArtePiazza engine) and
  recoloured to DQ5's item icon palette.
* Recruit chances: the official smartphone Monster Magnet table, as listed on
  [dragon-quest.org](https://dragon-quest.org/wiki/Monster_magnet).
* Code: the recruit roll and the 7-row casino list were written in Thumb assembly (ARM9 and
  overlays 0, 19 and 27). The EUR and JPN patches use the same code, located by pattern matching.
* Files rebuilt with ndspy, without touching the rest of the game. Tested in DeSmuME (all three
  regions boot, casino exchange works) and with a real battle to check the recruit chance. Also
  played on melonDS.

## More screenshots

| | |
|---|---|
| ![ES](screenshots/casino_ES.png) | ![FR](screenshots/casino_FR.png) |
| ![DE](screenshots/equipado_DE.png) | ![IT](screenshots/equipado_IT.png) |
| ![JA](screenshots/casino_JA.png) | ![JA](screenshots/canje_JA.png) |

## Credits

- **Ivan Ferrel**: idea, design and testing.

## Legal

Unofficial fan patch, not affiliated with Square Enix or ArtePiazza. *Dragon Quest* is a trademark of Square Enix.
No ROM is included: you need your own copy of the game. Please don't share patched ROMs.
