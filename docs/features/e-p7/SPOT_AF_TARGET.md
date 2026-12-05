# E-P7 spot metering at the AF target: present, without a menu row

E-P7 build 1100 can put the spot of its three spot metering modes on the AF
target instead of the centre of the frame. The exposure code, three settings
and the main menu's records for an extra row are all in the firmware; no menu
of this body lists the settings, so they stay at their default. Set to 1, the
spot follows the AF target while framing.

Input: `OLY_E_142_1100_0000_0000.BIN`, SHA-256
`9d1610124ad98f6edae4540182205f06c9c703d9033ef0c4f19847193f95eaeb`, component
`0x100` build 1100. Addresses are runtime addresses of that component (decoded
offset + `0x60020020`).

**Evidence.** Code locations come from disassembly. Behaviour marked *camera*
was observed on one physical E-P7, first with the settings written through the
stock debug shell and then with a modified build of this firmware (the
[caduceus-ep7](https://github.com/cakelesscoder/caduceus-ep7) `spot_af` layer,
which holds the implementation and its site checks). Nothing here was run in
an emulator. Other bodies and builds are not covered.

## What the firmware has

| Part | Where | Notes |
| --- | --- | --- |
| Spot placement | function `60428b38`, called at `60428056` | runs with the live exposure calculation; inputs are bytes +14 and +10 of the 124-byte exposure input at `622a084c` |
| Conditions | property `6761` index 0 (setting 1598) is 0; a spot metering mode is set (byte `622a0790`) | otherwise the spot stays in the centre |
| Setting per mode | Spot: key `9681` (setting 1075), read at `60428be5`; Spot Highlight: `f931` (1076), `60428c05`; Spot Shadow: `f941` (1077), `60428c22` and `60428c45` | values 0 / 1, default 0; stored, saved and reset like any setting |
| Result | flag byte `622a0954`, spot position in the u16 pair `622a095c` / `622a095e` (640 × 480 units) | the flag is what the shooting interface's `getAfPointSpotMetering` reports (through `60428b28`) |

With a setting at 1 the exposure follows the AF target as it is moved, without
a half-press, and the setting survives a power cycle; a full reset clears it
(*camera*).

## Showing a setting as a main-menu row

Shooting Menu 1 already carries complete records for one more inline row,
setting 685 (Keystone Comp.), which this body does not list. A row needs:

| Record | Where | Layout |
| --- | --- | --- |
| Row list of the page | record `61150ab4`: `{u16 0, u16 count, u32 list}`, list of u16 row ids (stock `61150a30`: 10003, 111, 34, 1, 1038) | a row id is the setting's number |
| Inline rows | list A of the page's column record, `6114acb0`: 4 × `{u32 0, u32 id, u32 0}` (34, 685, 1, 1038) | Right opens a value column for these |
| Label, help | page record `6117b1b4`: lists `6117a0cc` and `6117a360` of `{u32 id, u16 kind, u16 string, u32 pointer}` | kind 4: string id; kind 5: literal text at the pointer |
| Value lists | the page record's two tables `6117af0c` (6 entries) and `6117a05c` (4) of `{u16 id, u16 count, u32 list}` | list entries as label entries, with the value in place of the id |
| Value column type | table `6117ed0e`, 19 × `{u16 id, u16 type}`, read by the column builder `60e1086c` (loop at `60e109ba`) | type 1 is the plain list; a row without an entry opens an empty column (*camera*) |

Renaming the records of row 685 to another two-valued setting and adding the id
to the row list gives a working row: label, value column, selection and help
(*camera*, setting 1075). Literal text works for the label, the values and the
help; a help text breaks its lines with CR LF (*camera*). The allowed values
come from the settings validator, and the row greys out by the setting's own
rule in the item condition table.

Reading setting 1075's key at the two other modes' read sites (operands only)
lets one row cover the three spot modes (*camera*).

## Limits of this note

- One camera, one firmware build. Addresses do not carry to other bodies.
- The firmware changes are not part of this repository.
- Behaviour with several AF targets, tracking or the touch frame was not
  studied; the tracking branch of `60428b38` was read, not tested.
- Why the body ships the settings without a menu row is not known.
