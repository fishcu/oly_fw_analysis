# E-P7 High Res Shot: present capture, missing combine

E-P7 build 1100 contains the tripod High Res capture path of its siblings: the
flag, the sequence attribute, the 8-frame sensor-shift burst and the High Res
picture sizes. No stock code sets the flag, and the parts that combine the
frames and end the sequence are not usable on this body. With the flag
answered and a few limits widened, the stock code shifts the sensor and takes
the eight raw frames; a merge then has to be supplied.

Input: `OLY_E_142_1100_0000_0000.BIN`, SHA-256
`9d1610124ad98f6edae4540182205f06c9c703d9033ef0c4f19847193f95eaeb`, component
`0x100` build 1100. Addresses are runtime addresses of that component (decoded
offset + `0x60020020`).

**Evidence.** Code locations come from disassembly. Behaviour marked *camera*
was observed on one physical E-P7 running a modified build of this firmware
(the [caduceus-ep7 High Res layer](https://github.com/cakelesscoder/caduceus-ep7/pull/75),
which holds the implementation and its site checks). Nothing here was run in
an emulator. Other bodies and builds are not covered.

## What the firmware has

| Part | Where | Notes |
| --- | --- | --- |
| High Res flag | setting 758, property key `f0c1` | read in the sequence judge at `6093531d` (`mov 758,d0`, getter call, `cmp 1,d0`); sets sequence attribute `0x4000` |
| Menu item | setting 775 (High Res Shot), delay setting 759 / key `f0d2` | hidden on this body |
| Sequence attributes | word `61facd64`, test `6093474c` (mask in `d0`) | about 60 application tests of `0x4000` |
| Continue mode | byte `6223dabc` | 1 sequential, 3 silent high-speed, 4 High Res |
| Sequencer states | 20-byte records near `6042d678` | `HsContTake` entry `602a0d95` (its table word at `6042d76c`), `PixShiftSrEnd` after the last frame |
| Sensor positions | `601a9c3c`, 8 × (X1, X2, Y) | driven by the stock sequence, no extra stabiliser command needed (*camera*) |
| Frame group | frame manager tests at `6029b5e6` / `6029ba72` | property `f0c1` selects the 8-frame group `0x4f00` |
| Picture sizes | `60b0a93e`, records of width, height, size id, orientation | ids 20 = 8160 × 6120 and 21 = 5760 × 4320; selected by setting 867 |

## What it takes to run the burst

Observed on the camera, each needed in turn:

1. The flag read answers 1. Setting 758 itself can stay 0: with it stored as 1
   the stock record layer starts its own High Res pass.
2. Property `f0c1` reads 1 for the frame manager, so the frames come from the
   8-frame group.
3. The take proxy accepts 8 requests instead of 4 (`cmp 4,d0` at `60298f32`,
   with its request queue enlarged) and its request's frame limit (u16 at +18)
   is 8.
4. A released shutter must not end the burst early: the take sequencer's
   handler of the release events sets an abort bit at `602a344d`.

The burst then runs in continue mode 4 and delivers 8 raw frames of
5200 × 3904, 12 bit packed (10 pixels in 16 bytes, rows of 8320 bytes), frame
*k* at `b0000000` + *k* × `1efa000` (*camera*).

## What is missing

- **The combine.** The image-processor program that merges the frames on other
  bodies is not in this component. The record layer clears the per-frame
  super-resolution flag at `603e6827`.
- **The combined-shot controller.** The application's "recording done" handler
  (`60942536`) calls a release (`609166e4`) through the pointer at the sequence
  object's +716 for sequences with attribute `0x4200`. The pointer is 0 after a
  High Res burst: address error at `609167c7` (*camera*).
- **The end of the sequence.** With attribute `0x4000` set, the application
  waits for a combine before it hands the UI back. With Rec View on, the review
  does that; with Rec View off, MENU and OK stay dead until a power cycle
  (*camera*). Taking `0x4000` off the attribute word before the burst's end is
  reported (at the start of the 8th frame) makes the application end the
  sequence as a normal burst (*camera*). Taking it off at the first "recording
  done" is too late.
- **The High Res JPEG qualities.** Setting 867 and the two picture sizes exist,
  and the stock quality list of a High Res drive offers them, but nothing on
  this body develops them.

Giving the attribute to every silent sequential burst produces the same UI lock
after any such burst (*camera*): the flag has to be answered for the High Res
drive only.

## Frame geometry

Measured on the frames of real bursts. In half pixels from frame 1 (rows,
columns) the eight frames sit at (0,0), (1,−3), (−2,−4), (−3,−1), (−2,2),
(−4,2), (−5,−1), (−5,−3). Frames 1, 3, 5, 6 lie on whole pixels and frames
2, 4, 7, 8 half a pixel off in both directions; each set has all four Bayer
colours at one half of a doubled grid's cells, and those cells are the green
sites of the doubled mosaic. A merge can therefore take every green output
pixel from one frame's own sample and needs interpolation only for red and
blue.

Light that changes between the exposures shows as a line or grid pattern at the
pixel pitch. A gain per frame removes a change of the whole picture; a change
by place or colour (screens, mixed or flickering lamps) remains. One burst
beside a monitor differed by 39 % in red and 5 to 30 % in green depending on
the place.

## Building blocks found on the way

All *camera*-confirmed as used by the working layer:

| Function | Address | Contract |
| --- | --- | --- |
| Run a function on another CPU | `60056716` | `d0` CPU 0…2, `a0` function, `a1` argument; returns at once, same-CPU calls run directly |
| Queued DMA copy | `6035175e` | `d0` size, `a0` destination, `a1` source; asynchronous |
| Lossless raw compressor | `60bb33f8` start, `60bb34df` wait | description: source, destination, size (u32); width, height, bits (u16); accepts 10400 × 7792 |
| Image pool buffer | `603ecb42` / `603ecbe1` | pool 3 gave 5.3 MB during a burst's save |
| Property override table | flag `a26ffa84`, 4096 entries at `a2707a88` | an entry written at run time works like a line of the card's parameter CSV |

The body has three CPUs with about 4 KB of data cache each; one instruction
takes about 7.3 ns and `mulu` about 13 instructions. A merge of the eight
frames took 16.4 s on one CPU and 6.4 s shared between three.

The stock debug shell prints the application's events and procedure starts
after `app dbglvl ffffffff`, and the take sequencer's states after
`take dbgmode 1`. Comparing such traces of a working and a failing burst located
the end-of-sequence problem.

## Limits of this note

- One camera, one firmware build. Addresses do not carry to other bodies.
- The merge and the firmware changes are not part of this repository.
- Why the application's High Res ending cannot complete is inferred from the
  attribute tests and the camera's behaviour; its combine path was not traced.
- The stabiliser's accuracy was judged from merged pictures, not measured.
