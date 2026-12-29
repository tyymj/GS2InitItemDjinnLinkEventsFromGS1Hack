# GS2InitItemDjinnLinkEventsFromGS1Hack

# Patch Notes — Golden Sun: The Lost Age (AGFE01): Items + Djinn + Six GS1-Link Events

All work was done on a copy. **The source ROM was not modified.**

## 1. Files

| File | Size | MD5 | SHA1 |
|---|---|---|---|
| `Golden Sun - The Lost Age (USA, Europe).gba`                    | 16,777,216 | `8efe8b2aaed97149e897570cd123ff6e` | `b500663220cb9bf56b9f8e8c0c544f1d6fa3a824` |
| `Golden Sun - The Lost Age (USA, Europe).items_djinn_6flags.ips` | 354        | `30989392070c6e3d88a4c3729d14ff23` | `732a6a8cb67c75a13b436365963a4b2fd6ba1888` |


### IPS records (format: `PATCH` header, RAW records, `EOF` trailer)

| Offset | Length | Purpose |
|---|---|---|
| `0x0AE74E` | 4 | NOP out the `BL gmPartyBalanceDjinn` call in `gmPartyAddIsaacsParty` (reunion) |
| `0x0AE8D4` | 208 | Deterministic Djinn handout + six event flags (84 B code, 62 x NOP `c0 46`) |
| `0x0C0FE4` | 26 | Isaac `items[13]` in `CharacterDefinitionTable` |
| `0x0C1098` | 26 | Garet `items[13]` |
| `0x0C114C` | 26 | Ivan `items[13]` |
| `0x0C1200` | 26 | Mia `items[13]` |

Only these six regions differ from the source ROM; the GBA header (`0xA0..0xBD`) and its complement
checksum (`0x2E`) are untouched, file size is unchanged.

### When the patch takes effect

Everything here applies to **New Game** when the player answers **No** to
"Transfer data from Golden Sun?" (the default, no-transfer path):

1. `gmMainRoutineStateInitDefaults()` clears all flags/units and calls `gmPartyInitCharacters()`
   (items + levels).
2. The transfer prompt is shown.
3. Answer **No** -> `gmDataTransferGiveDefaultDjinn()` runs (our Djinn + flags patch lives here).
4. Answer **Yes** (link or password) -> `gmDataTransferApply()` overwrites Isaac/Garet/Ivan/Mia's
   units and the six flags with Golden Sun 1 data; the Djinn/flag patch is not used on that path,
   while the item table patch is overwritten as well (items come from the GS1 save).

---

## 2. Items (pure data, no code)

### 2.1 How the game builds starting inventories

- Table: `CharacterDefinitionTable` at ROM `0xC0F4C`, 8 rows x 180 bytes (`0xB4`), indexed by
  character id: 0 Isaac, 1 Garet, 2 Ivan, 3 Mia, 4 Felix, 5 Jenna, 6 Sheba, 7 Piers.
- Each row has `Uint16 items[13]` at row + 152 (`0x98`), i.e. at
  `0xC0FE4 / 0xC1098 / 0xC114C / 0xC1200` for Isaac / Garet / Ivan / Mia.
- `gmPartyInitCharacters()` (ROM `0xAF7AC`) iterates the table for each character:
  clear 15 inventory slots, then for `i = 0..12`:
  `slot = gmInventoryAddItem(unit, items[i] & 0x1FF)` (ROM `0x80AED6C`) followed immediately by
  `gmInventoryEquip(unit, slot)` (ROM `0x80AEF34`); afterwards `gmUnitUpdateClass`, set gauges,
  `gmUnitLevelUpTo(startingLevel)` (28 for Isaac..Mia), class/stat recalculation.
- Consequences of the add-then-equip loop:
  - **Equippable items are always equipped.** For an equipment type (weapon/armor/shield/helm/
    boots/ring/shirt) only one item stays equipped: a later item of the same type unequips the
    earlier one. So "the last item of each type in the list" is the one left equipped.
  - **Psynergy items (`ITEM_TYPE_PSYNERGY`, e.g. Orb of Force) never displace anything** and, since
    every character can equip them, they always end up held (`0x200` bit set) and teach their
    ability once the Psynergy list is rebuilt.
  - **Non-equippable items** (all consumables; equipMask = 0) stay in inventory unequipped.
  - **Stackable items** merge: repeating the same id N times yields one slot with quantity N
    (quantity is stored in bits 11..15 as `qty - 1`). Each unit costs one table entry.
  - `0x0000` entries are harmless (Add(0) writes 0, Equip fails).

### 2.2 Patched rows (slot order = add order)

| Char | Address | items[13] (u16 hex) | Bytes (26 B) |
|---|---|---|---|
| Isaac | `0xC0FE4` | `A4 97 09 84 60 54 C8 10C 04 50 79 96 E5` | `a4 00 97 00 09 00 84 00 60 00 54 00 c8 00 0c 01 04 00 50 00 79 00 96 00 e5 00` |
| Garet | `0xC1098` | `21 50 79 96 BF BF BF BF C0 C0 C0 C0 C1` | `21 00 50 00 79 00 96 00 bf 00 bf 00 bf 00 bf 00 c0 00 c0 00 c0 00 c0 00 c1 00` |
| Ivan | `0xC114C` | `13 5E 8B A9 C1 C1 C1 C2 C2 C2 C2 C2 C3` | `13 00 5e 00 8b 00 a9 00 c1 00 c1 00 c1 00 c2 00 c2 00 c2 00 c2 00 c2 00 c3 00` |
| Mia | `0xC1200` | `2E 5E 8B A9 C3 C3 C3 C4 C4 C4 C4 E5 E5` | `2e 00 5e 00 8b 00 a9 00 c3 00 c3 00 c3 00 c4 00 c4 00 c4 00 c4 00 e5 00 e5 00` |

Rows 4..7 (Felix, Jenna, Sheba, Piers) are **unchanged** (vanilla starting items).

### 2.3 Per-character details and resulting inventory

Item ids: `0xA4` Lure Cap, `0x97` Warrior's Helm, `0x09` Gaia Blade, `0x84` Spirit Gloves,
`0x60` Storm Gear, `0x54` Asura's Armor, `0xC8` Orb of Force, `0x10C` Cleric's Ring,
`0x04` Great Sword, `0x50` Steel Armor, `0x79` Knight's Shield, `0x96` Knight's Helm,
`0x21` Great Axe, `0x13` Master Rapier, `0x5E` Silver Vest, `0x8B` Silver Armlet,
`0xA9` Platinum Circlet, `0x2E` War Mace, `0xBF` Power Bread, `0xC0` Cookie, `0xC1` Apple,
`0xC2` Hard Nut, `0xC3` Mint, `0xC4` Lucky Pepper, `0xE5` Lucky Medal.

**Isaac** — 4 defaults + all 8 extra items from my2.srm; the 6 `EQUIP_ALL`/warrior extras are placed
before their default counterparts so the defaults keep the equipment slots:
1. `A4` Lure Cap (HELM) -> equipped, later displaced by Warrior's Helm / Knight's Helm
2. `97` Warrior's Helm (HELM) -> equipped, later displaced by Knight's Helm
3. `09` Gaia Blade (WEAPON) -> equipped, later displaced by Great Sword
4. `84` Spirit Gloves (SHIELD) -> equipped, later displaced by Knight's Shield
5. `60` Storm Gear (ARMOR) -> equipped, later displaced by Asura's Armor / Steel Armor
6. `54` Asura's Armor (ARMOR) -> equipped, later displaced by Steel Armor
7. `C8` Orb of Force (PSYNERGY) -> **held** (cannot be displaced in pure data)
8. `10C` Cleric's Ring (RING) -> **equipped** (no default ring can displace it in pure data)
9. `04` Great Sword (WEAPON) -> queued equipped
10. `50` Steel Armor (ARMOR) -> queued equipped
11. `79` Knight's Shield (SHIELD) -> queued equipped
12. `96` Knight's Helm (HELM) -> queued equipped
13. `E5` Lucky Medal x1

Resulting inventory (raw u16, `0x200` = equipped, bits 11-15 = qty-1):
`00A4 0097 0009 0084 0060 0054 02C8 030C 0204 0250 0279 0296 00E5`
-> equipped: Great Sword, Steel Armor, Knight's Shield, Knight's Helm, Orb of Force (held,
teaches ABILITY_FORCE = 0x8E, appears as `0x408E` in the Psynergy list), Cleric's Ring;
unequipped: Lure Cap, Warrior's Helm, Gaia Blade, Spirit Gloves, Storm Gear, Asura's Armor;
Lucky Medal x1.

**Garet** — defaults: Great Axe, Steel Armor, Knight's Shield, Knight's Helm; then
Power Bread x4, Cookie x4, Apple x1.
Raw: `0221 0250 0279 0296 18BF 18C0 00C1`.

**Ivan** — defaults: Master Rapier, Silver Vest, Silver Armlet, Platinum Circlet; then
Apple x3, Hard Nut x5, Mint x1.
Raw: `0213 025E 028B 02A9 10C1 20C2 00C3`.

**Mia** — defaults: War Mace, Silver Vest, Silver Armlet, Platinum Circlet; then
Mint x3, Lucky Pepper x4, Lucky Medal x2.
Raw: `022E 025E 028B 02A9 10C3 18C4 08E5`.

**Party totals:** Power Bread 4, Cookie 4, Apple 4 (1 + 3), Hard Nut 5, Mint 4 (1 + 3),
Lucky Pepper 4, Lucky Medal 3 (1 + 2); all 8 of Isaac's extra items are present.
Consumables are non-equippable, so Garet/Ivan/Mia's default equipment is unaffected.

### 2.4 Why the items are not byte-identical to my2.srm (pure-data limits)

- The table holds only 13 entries per character, each entry is auto-equipped and adds one unit.
  With 16 default entries fixed and 8 entries used by Isaac's extras, the four tables have
  `52 - 16 - 8 = 28` entries left for consumables, while my2.srm holds 45 units in Mia's inventory
  (4/4/4/5/4/4/20). Filling all leftovers gives 25 units + Lucky Medal x3 = 28.
- Orb of Force (PSYNERGY, equipMask ALL) and Cleric's Ring (RING, equipMask ALL, no default ring)
  always end up held/equipped in pure data. Unequipping them in-game restores the my2 state.
- Isaac's slot order is extras-first, defaults-last (necessary so the defaults stay equipped).
- Consumables live on Garet/Ivan/Mia/Isaac instead of Mia only; the party joins together at the
  reunion, and items can be traded freely in the menu, so this is functionally equivalent.

---

## 3. Djinn (code patch at `0x0AE8D4`)

### 3.1 Vanilla behaviour (no-transfer New Game)

`gmDataTransferGiveDefaultDjinn()` at ROM `0xAE868..0xAEA2F` is called from the Clear scene
(`clear.c`) when the player answers No to the transfer prompt:

- Gives Flint (Venus 0) to Isaac and Fizz (Mercury 0) to Mia.
- Picks 16 more GS1 Djinn at random (probability table `DataTransferDjinnChances` at `0xB1290`,
  4 elements x 7 Djinn, `gmDjinnGiveToParty` gives to the member holding the fewest, element counts
  kept within one) -> 18 Djinn in total.
- `gmDjinnSetAllForParty()` sets them all; the 28 `FLAG_DJINNI` bits (0x30..0x7F) are mirrored into
  `FLAG_TRANSFERRED_DJINN_FIRST` (0x800..0x81B, 7 bits per element, element order
  Venus, Mercury, Mars, Jupiter) and then cleared; the party is restored (Felix/Jenna).

At the reunion (Contigo) `gmPartyAddIsaacsParty()` (ROM `0xAE6E4`) copies 0x800..0x81B into
`FLAG_DJINNI`, adds Isaac/Garet/Ivan/Mia, balances Djinn across all 8 party members
(`gmPartyBalanceDjinn`, ROM `0xAE358`), sets everything and restores HP/PP.

### 3.2 Patched behaviour

The original block `0xAE8D4..0xAE9A3` (208 bytes: "Flint/Fizz + 16 random") is replaced in place by
84 bytes of Thumb-1 code followed by 62 `NOP`s (`c0 46`):

```
0AE8D4  movs r5,#0                       ; j = 0..6
0AE8D6  movs r0,#0 ; movs r1,#0          ; Isaac(0), Venus(0)
0AE8DA  mov  r2,r5
0AE8DC  bl   0x080AE834                  ; gmDjinnAddFoundToOwner(unit, element, djinn)
0AE8E0  adds r5,#1 ; cmp r5,#7 ; blt 0AE8D6
0AE8E6  ... same loop with (r0=1, r1=2)  ; Garet(1), Mars(2)
0AE8F8  ... same loop with (r0=2, r1=3)  ; Ivan(2), Jupiter(3)
0AE90A  ... same loop with (r0=3, r1=1)  ; Mia(3), Mercury(1)
0AE91C  ldr  r0,[pc,#4]                  ; literal at 0xAE924 = 0x02000144
0AE91E  movs r1,#0x3F
0AE920  strb r1,[r0]                     ; GameFlagBytes[0x104] = 0x3F  (flags 0x820..0x825)
0AE922  mov  r8,r8                       ; padding to 4-byte literal alignment
0AE924  .word 0x02000144
0AE928..0AE9A3  62 x NOP (c0 46)
```

- `gmDjinnAddFoundToOwner` (ROM `0xAE834`) gives the Djinni to the unit (held bit + held count),
  puts it on standby in the recovery list and sets `FLAG_DJINNI(0x30 + element*20 + index)`.
- Execution then falls through to the untouched original code at `0xAE9A4`:
  `BL gmDjinnSetAllForParty` (0x80B1004) sets every held Djinni, then the original loop at
  `0xAE9A8..0xAE9EC` mirrors `FLAG_DJINNI(i*20+j)` to `FLAG_TRANSFERRED_DJINN_FIRST(0x800 + i*7 + j)`
  and clears `FLAG_DJINNI`, then `0xAE9EE..0xAEA16` removes Isaac..Mia and restores the saved party.
- The function prologue/epilogue, the literal pool at `0xAEA28` (`0x02000240`, `0x080B1290`), and
  everything outside `0xAE8D4..0xAE9A3` are untouched. Only r0-r3/r5 are used; r7 (UNIT*), r8
  (&CharacterNewGameIds entry) and sl (character definition) are preserved for the caller.

### 3.3 Resulting Djinn per character

| Owner (unit id) | Element | Djinn index 0..6 (bit 0x7F) |
|---|---|---|
| Isaac (0) | Venus (0) | Flint, Granite, Quartz, Vine, Sap, Ground, Bane |
| Garet (1) | Mars (2) | Forge, Fever, Corona, Scorch, Ember, Flash, Torch |
| Ivan (2) | Jupiter (3) | Gust, Breeze, Zephyr, Smog, Kite, Squall, Luff |
| Mia (3) | Mercury (1) | Fizz, Sleet, Mist, Spritz, Hail, Tonic, Dew |

In the first save after New Game:
- Unit records: `djinnHeld[own element] = 0x7F`, `djinnSet[own element] = 0x7F`,
  `djinnHeldCounts = 7`, `djinnSetCounts = 7` (for the other three elements all zero).
- Flags `0x800..0x81B` (28 bits) all set -> save bytes `slot+0x150..0x153 = FF FF FF 0F`.
- Vanilla would have 18 Djinn spread over the four elements (roughly 5/5/4/4) and a random subset.

### 3.4 Reunion guard (optional, at `0x0AE74E`)

At `0xAE74C` the original code is `movs r0,#0` followed at `0xAE74E` by
`bl 0x080AE358` (`gmPartyBalanceDjinn`, bytes `ff f7 03 fe`) inside `gmPartyAddIsaacsParty`.
The patch replaces the 4-byte BL at `0xAE74E` with two NOPs (`c0 46 c0 46`). Without this, at the
reunion the balance routine moves Djinn away from whoever holds more than one above the party
minimum (with 28 GS1 Djinn + whatever TLA Djinn Felix's party has collected, the 7-per-character
layout would be redistributed). Revert by writing `ff f7 03 fe` back at `0xAE74E`.

Note: the reunion still runs the vanilla `gmPartyGiveItemIfMissing` grants (Frost Jewel -> Mia,
Douse Drop -> Mia, Lifting Gem -> Garet, Carry Stone -> Isaac, Catch Beads -> Ivan) if those items
are missing, and adds `transferredCoins` (0 in a no-transfer game).

---

## 4. Six Golden Sun 1 link-event flags (code in the same 84-byte routine)

### 4.1 Flag layout

- TLA save: `GameFlagBytes[512]` starts at `slot + 0x50`; flag N -> byte `slot + 0x50 + (N >> 3)`,
  bit `N & 7`.
- The six flags are `0x820..0x825` -> **`slot + 0x154`, bits 0..5** (`0x820 >> 3 = 0x104`).
  Bits 6-7 (`0x826`, `0x827`) stay 0 (`0x826` is tested by `madra.c` but no code ever sets it).
- RAM address used by the patch: `GameFlagBytes` is at `0x02000040`, so the byte is
  `0x02000040 + 0x104 = 0x02000144`.
- The patch writes `0x3F` to that byte at New Game (No-transfer path), setting all six flags before
  the game begins; nothing later clears them.

### 4.2 GS1 flag -> TLA flag mapping and in-game effects

`DataTransferFlags` (ROM `0xB1284`, used by `gmDataTransferApply` ROM `0xAE410` on the Yes-path;
identical list in the password decoder `ClearImportedFlags`) maps six GS1 flag numbers to
`0x820 + i`:

| TLA flag | Save bit | GS1 source flag (number / meaning / GS1 setter) | TLA consumer and effect |
|---|---|---|---|
| `0x820` `FLAG_TRANSFERRED_DODONPA_LOCKED_UP` | `0x154` bit0 | `0x941` `FLAG_DODONPA_LOCKED_UP` — Donpa judges and locks up Dodonpa in Lunpa Fortress; Lunpa reopens and Hammet may leave (`lunpa_fortress.c:2657`) | `atteka_inlet.c:489` `scAttekaInletCheckForHammetsMessenger`: `0x820` && `FLAG_HAMMA_SHOWED_THE_WINGS` (0x9B1) && !`FLAG_HAMMETS_GIFT_DELIVERED` (0x9AD), stepping on deck metatile (32,20) -> Master Hammet's messenger scene -> gift chest (flag 0xFA7) gives `ITEM_ORIHALCON` (0x1B5) |
| `0x821` `FLAG_TRANSFERRED_WON_COLOSSO` | `0x154` bit1 | `0x951` `FLAG_WON_COLOSSO` — won the Colosso finals (`colosseum_navampa_match.c:1389`) | `shaman_village_cave.c:450` `scShamanVillageCaveMeetGladiators`: `0x821` && Isaac in party, metatiles (12,14)/(13,14) -> Satrage/Azart/Navampa rematch -> `ITEM_GOLDEN_SHIRT` (0x190) left on the floor to pick up. Pre-reunion cameos controlled by 0x821: Madra rooms (Morgan & Dekka, `madra_rooms.c:702`), Mikasalla rooms (Galahad, `mikasalla_rooms.c:329`) |
| `0x822` `FLAG_TRANSFERRED_ISAAC_SAVED_ULMUCH` | `0x154` bit2 | `0x8B3` `FLAG_HSU_RESCUED_WITHOUT_PARTY` — Hsu was freed without the party (set when returning to Alpine Crossing from the north road or via Lamakan Desert, `alpine_crossing_lama_temple.c:1066`). **Inverted**: TLA sets `0x822` when the GS1 bit is clear (i.e. Isaac freed Hsu himself with Lift) | `champa.c:519` `scChampaFeizhiArrives`: `0x822` && (non-Japanese editions) Isaac not yet in party; walking past the six gravestones, metatiles (18-20,35) -> Feizhi gives `ITEM_GOLDEN_RING` (0x19F), dropped on the path (flag `FLAG_FEIZHIS_GIFT_WAITING`) |
| `0x823` `FLAG_ISAAC_CLEARED_CROSSBONE_ISLE` | `0x154` bit3 | `0x8D1` `FLAG_CROSSBONE_ISLE_DEADBEARD_DEFEATED` — Deadbeard beaten (`crossbone_isle.c:556`) | `alhafra_rooms.c:487-499` `scAlhafraRoomsOverhearCrossboneIsleTale`: `0x823` && `FLAG_ALHAFRA_MAST_CLEARED` (0x8A7; Burst clears the last block on the ship's mast) && (non-JP) entered from the east (x >= 512) && !`FLAG_ALHAFRA_HEARD_OF_CROSSBONE_ISLE` (0x903), at the inn's 2F -> two sailors' dialogue, sets 0x903; no item |
| `0x824` `FLAG_TRANSFERRED_VISITED_SICK_DORA` | `0x154` bit4 | `0x81E` `FLAG_VISITED_SICK_DORA` — visited Dora in her sickbed (`cottage_rooms_b.c:1222`, after `FLAG_READ_THOUGHTS_ABOUT_DORA` 0x81C is known) | `prox.c:2253` ending scene: if set, Isaac and Kyle have two extra lines about Dora's illness; no item |
| `0x825` `FLAG_TRANSFERRED_VAULT_WARNED_OF_ESCAPED_THIEVES` | `0x154` bit5 | `0x868` `FLAG_VAULT_WARNED_OF_ESCAPED_THIEVES` — learned in Vault that the thieves escaped (`log_rooms_b.c:196` mayor's welcome-back; `vault_revisit.c:191/321` old man by the jail, talk or Mind Read) | `madra.c:1348` `scMadraMeetKarst` (after Piers's farewell and the mayor's Cyclone Chip): `0x825` (or 0x826, never set) -> sets `FLAG_BANDIT_ON_WORLD_MAP` (0xA76) -> `world_map.c:1065` ambush by the three Vault thieves: win -> `ITEM_GOLDEN_BOOTS` (0x198) appears on the map (`FLAG_GOLDEN_BOOTS_ON_MAP` 0xA77); lose -> joke scene, no reward |

Notes:
- `gmDataTransferApply` applies the flags via the loop at `0xAE484..0xAE4B0` (`gmFlagBitsTest`
  helper at `0xAE3FC`) and handles the inversion for 0x822 at `0xAE4B2..0xAE4D0`.
- The password path (`clear.c` `ClearImportedFlags`, same six GS1 numbers) decodes
  `PASSWORD_FLAGS_BYTE` bits 0..5 into the same mapping; GS1 packs them from
  `FileScreenPasswordFlags` (`file_screen.c:1578`).
- Because the flags are set at New Game (not only at the reunion), each event fires the first time
  its own scene conditions are met (e.g. the bandit ambush right after leaving Madra, Feizhi in
  Champa before the reunion, the messenger after Hamma shows the wings, etc.).

---

## 5. Verification performed (static)

- IPS applied to the source ROM with an independent applier equals the patched GBA byte-for-byte.
- Full diff source vs patched: 51 contiguous sub-ranges, all inside the six IPS records
  (unchanged bytes inside a record produce gaps). No diff elsewhere.
- GBA header (`0xA0..0xBD`) unchanged; header complement checksum `0xBD = 0x2E`; size 16 MiB.
- Disassembly of the patched regions (capstone, Thumb) confirms:
  - `0xAE74E`: two `mov r8,r8` (NOP);
  - `0xAE8D4..0xAE923`: four 7-iteration loops with `bl 0x080AE834`, then
    `ldr r0,[pc,#4]` / `movs r1,#0x3f` / `strb r1,[r0]`, literal `0x02000144` at `0xAE924`;
  - `0xAE928..0xAE9A3`: 62 x `c0 46`; execution continues at `0xAE9A4` (`bl 0x80B1004`).
  - Only 16-bit Thumb-1 encodings are used (no Thumb-2 `ldr.w` etc.), valid on ARM7TDMI.
- Item table simulated with the decompiled `gmInventoryAddItem` + `gmInventoryEquip` rules
  (stacking, equip masks, type displacement) gives the inventories listed in section 2.3; rows 4-7
  compared unchanged against the source ROM.
- Not run in an emulator here (none installed): runtime verification steps are below.

## 6. Runtime verification (emulator)

1. Start the patched GBA (or source ROM + IPS); New Game; answer **No** to the transfer prompt;
   save once in-game.
2. In the save's valid slot (base = 0x0000/0x3000/0x6000/0x9000/0xC000, header `CAMELOT`):
   - `slot+0x150..0x153` = `FF FF FF 0F` (28 Djinn transfer flags);
   - `slot+0x154` = `3F` (six event flags);
   - inventory raw u16:
     - Isaac `slot+0x608`: `00A4 0097 0009 0084 0060 0054 02C8 030C 0204 0250 0279 0296 00E5`
     - Garet `slot+0x754`: `0221 0250 0279 0296 18BF 18C0 00C1`
     - Ivan  `slot+0x8A0`: `0213 025E 028B 02A9 10C1 20C2 00C3`
     - Mia   `slot+0x9EC`: `022E 025E 028B 02A9 10C3 18C4 08E5`
   - Djinn (held/set words at `unit+0xF8`/`unit+0x108`, counts at `+0x118`/`+0x11C`):
     Isaac Venus `7F`/`7F`/7, Garet Mars `7F`, Ivan Jupiter `7F`, Mia Mercury `7F`.
3. Derived fields (classId, Psynergy list, panel stats) are recalculated by the game from the
   7 set Djinn (e.g. Isaac classId `0x04` Lord), so they differ from the stale editor values in
   my2.srm (e.g. `0x47`) - expected.
