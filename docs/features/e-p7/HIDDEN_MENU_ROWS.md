# E-P7 menu rows the firmware carries and does not show

E-P7 build 1100 shares its menu tables with larger bodies. Its menu pages hold
complete records for rows the camera never lists: label, help text, value list
and the entry that opens the value column or a sub-page. A row is hidden only by
being left out of its page's row list. Listing it is a data change, and several
such rows then work.

Input: `OLY_E_142_1100_0000_0000.BIN`, SHA-256
`9d1610124ad98f6edae4540182205f06c9c703d9033ef0c4f19847193f95eaeb`, component
`0x100` build 1100. Addresses are runtime addresses of that component (decoded
offset + `0x60020020`).

**Evidence.** Table layouts and code locations come from the image. Behaviour
marked *camera* was observed on one physical E-P7 running modified builds of
this firmware (the [caduceus-ep7](https://github.com/cakelesscoder/caduceus-ep7)
layers `ev_iso_step`, `focus_ring` and `peaking_page`, which hold the
implementation and its checks). Nothing here was run in an emulator. Other
bodies and builds are not covered.

## How a Custom Menu page is described

| Part | Where | Layout |
| --- | --- | --- |
| Pages, two menu trees | `6117e998` (23 entries), `61160efc` (24) | 20 bytes: label, records pointer, guide labels, u16 page id, u16 count |
| Row records of a page | e.g. page A `6117d824` / `6115fd28`, C `6117dc80` / `61160184`, D `6117df2c` / `61160430` | 36 bytes: u16 row id, u16 values, u16 values of the second list, u16 0, label and help (u16 kind, u16 string, u32 pointer each), value list, 0, second value list |
| Value entries | pointed to by a record | 12 bytes: u32 value, u16 kind, u16 string, u32 pointer; kind 4 is a string id, kind 5 literal text |
| Rows a page shows | table `61150bb4`, one record per column mode: `{u16 0, u16 count, u32 list}` | list of u16 row ids; a row id is the setting's number |
| Inline value column | list A of the page's kind, 12 bytes `{0, id, 0}` | Right or OK opens the row's values |
| Value column type | `61161198`, 97 × `{u16 id, u16 type}` | 1 is the drop-down list; a listed row without an entry gets a bare value box (*camera*) |

The records are supersets. Page A (AF/MF) lists 4 rows and has records for 20;
page D (exposure) lists 4 of 7. A main-menu tab is drawn by a different viewer
with its own tables and shows seven rows at most: an eighth breaks the page's
drawing (*camera*).

## Rows tried

| Row | Setting | Page | Result |
| --- | --- | --- | --- |
| EV Step (1/3, 1/2, 1 EV) | 64 | D | works: the new steps can be chosen and are used (*camera*) |
| ISO Step (1/3, 1 EV) | 141 | D | works (*camera*) |
| Peaking page: Peaking Color, Highlight Intensity, Image Brightness Adj. | 566, 756, 757 | screen (14, 84), record `6114c594` | works when the Peaking Color row's two transitions (`61148664`, `611487fc`) point at (14, 84) in place of the colour picker (8, 189) (*camera*) |
| Focus Ring (direction) | 38 | A | row works; no effect with a Panasonic lens, Olympus lens not tried (*camera*). The lens module copies the setting into its state at `606d4880` and watches it for a change at `606bca98`; no body-side reversal of the ring was found, so it looks like a parameter passed to the lens |
| Frame Rate (Normal / High) | 271 | C | row and values show (*camera*); effect not judged |
| AF Focus Adj. | 578 | A | greyed out (*camera*) |
| Bracketing, with its page of AE / WB / FL / ISO / ART / Focus BKT | 605, 476, … | screen (14, 31) | page opens and stores values, the display shows BKT, but no frame is bracketed (*camera*); see below |

## Bracketing: menu present, hand-over missing

The exposure record takes its bracket step from setting 5 and only while
setting 1494 is 1 or 4. The sequence judge's AE bracket path (`609351e9`,
trace name `AE_BKT_SPECIAL`) tests setting 1494, setting 140 and shooting mode
215. With the menu's Bracketing switch (605) on and AE BKT (476) set, settings
5 and 1494 stay 0 (*camera*, memory dump), and no code was found that writes
them from the menu values. Writing 5 and 1494 by hand did not produce a bracket
and crashed the camera once a sequential drive was selected (*camera*). On this
body AE bracketing appears to be wired to one shooting mode, not to the menu.

## Other rows with records (not tried)

Page A: AF Scanner (1101), Bulb/Time Focusing (169), AF Area Pointer (570),
C-AF Lock (598), AF Limiter (1149) with its distance page, Preset MF distance
(1303), MF Clutch (1039). Page C: Art LV Mode (386), Histogram Settings (318),
Mode Guide (310). Shooting Menu 2: HDR (472), Keystone Comp. (685). Counts of
code locations that load a setting's key suggest which are read at all (AF
Scanner 23, AF Limiter 8, Preset MF 9), but a reader does not show that the
function completes on this body.

## Limits of this note

- One camera, one firmware build. Addresses do not carry to other bodies.
- The firmware changes are not part of this repository.
- "Works" means the behaviour named in the table was seen; side effects were
  not searched for.
- Which condition greys out AF Focus Adj. was not decoded.
