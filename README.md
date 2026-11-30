# TinyMaps

A map viewer core for TinyTang. Pan and zoom a pre-rendered OpenTopoMap-style
raster held in the dock SDRAM, at 1280x720.

Target: GW5AST-LV138PG484AC1/I0, revision C, open flow (yosys, nextpnr-himbaechel
and the apicula fork).

## State

Phases 0 to 3 are done and verified by simulation. The integration closes
timing, so the flow packs a bitstream, and that bitstream runs on the Tang. The
pack loader works on hardware too: an image sent over the BL616's UART lands in
the SDRAM and is drawn, which was checked on 2026-10-26 with a known test image
rather than by eye. An image appears in grey until a palette is sent with it,
and with the pack's palette the real map is on screen.

Panning and zooming work, and `tools/read_status.py` reports the viewport the
renderer is being given -- which is how the level-table defects that froze the
picture into one repeated row were found.

**The mouse drives a cursor**, drawn over the picture as a thirty-two-pixel
marker: a green frame while no button is down and a red crosshair while one is,
which is TinyCreature's own scheme, changed on the button state rather than on
movement. Motion moves the marker always but moves the land **only while the
left button is held**, so the left button is a hand that takes the map and lets
it go -- and it pulls the land the way the cursor goes, so dragging right sends
the picture right. A keyboard pan keeps the opposite mapping, since the arrows
move the view toward the arrow and a key press is not a hand. The
wheel zooms about the marker rather than about the middle of the screen: the
origin shift is the cursor's coordinates times the change in step, so the land
under the marker stays under it. `maps_link_rx` had been latching the mouse's
button byte and dropping it; it now forwards the buttons and says whether the
event came from the mouse or the keyboard, because a keyboard pan has no marker
to hold and keeps its own direction.

The top lines of every frame were corrupt for several cycles and are now fixed
and confirmed on hardware. The rows were not stale and not late: a capture with
the line store instrumented showed the store always held the right line, and a
stale-read marker never once fired. The fault was in `maps_video_rd`, which
started a new 256-byte line while the previous one was still open, because the
renderer's fetch engine drops `f_busy` on the last entry it accepts rather than
at the end of the SDRAM line. `sdram_ctrl` only queues a `vstart` and services it
when idle, so the stray pulse scheduled an extra line, and the old line's
`vdone` read as the new request's end-of-line and asked for one more: a row came
back one SDRAM line out of place. Only the blocking refetch path issues fetches
back to back, which is why the damage was confined to the first lines of a frame
and to the lines after a pan, and why which fetch it hit depended on SDRAM
latency. The adapter now holds a request until the channel is idle and inserts
one clear cycle between lines; `sim/tb_maps_line_store.sv` runs the real
renderer behind the real store and found sixty vstarts during a live line
before the fix and none after.

That testbench exists because the fault was invisible to everything else: the
renderer's own testbench bypasses the adapter, and a model of the channel that
behaves better than `sdram_ctrl` does not reproduce it.

**Three wide chains have now each been given their own clock**, which is what
this design needed and what the timing margin is made of. The renderer's row pair
(`S_ROWS`) and its fetch base address (`S_RADDR`) came first, and the
navigation's pan candidates (`N_PRE`) closed it: `N_PAN` was computing four
clamped candidates -- a 32-bit add, a compare and a mux each -- straight into the
same register's enable, and once the renderer's chains had moved that became the
critical path at 13.48 ns against a 13.47 ns period, with 1.27 ns of it a route
from a site to itself. Registering the candidates a cycle early took the 5 Mbaud
build from 74.21 to **82.21** MHz at seed 1 and from 74.97 to **84.35** at seed 7,
both of which now beat what the 2 Mbaud build manages at the same seeds
(82.41 and 78.79). The pattern is worth remembering: a wide chain in front of a
register's enable is the shape this design fails on, and the fix is always to
hoist the arithmetic into its own state.

**The link to the BL616 is the real ceiling on loading**, and it has been
measured rather than assumed: 190 kB/s at the board's 2 Mbaud, which is 95% of
that UART's wire rate, so the framing costs about 5% and there is nothing else
to win there.  At 5 Mbaud the same 4 MiB load takes 9.7 s instead of 22.0 s --
**431 kB/s**, 2.27 times faster -- and `LINK_BAUD` and `LINK_OVERSAMPLE` are
parameters on the top for it.  The oversampling is the constraint: sixteen
samples a bit needs sixteen clocks a bit, which caps a 74.25 MHz clock at
4.64 Mbaud, so 5 Mbaud runs at eight samples and a bit is still 14.85 clocks
wide.  12 Mbaud was tried and abandoned: it needs the 371.25 MHz clock the TMDS
serialiser owns, and the receiver with its baud accumulator closes at 189 MHz
against the 371 that domain demands -- a feedback loop that cannot be pipelined
to close a 2x gap.  Getting there needs a ~200 MHz clock the design does not
have.  The rate is a property of both ends: the BL616 only moves when asked,
with `fpgabaud` in its shell (a TinyTang patch this cycle), and a core built for
one rate against a link at the other is silent until one of them moves.

**Timing margin was found and fixed.** An eight-seed sweep before the fix gave
`hclk` between 66.63 and 75.65 MHz against the 74.25 MHz a 720p line needs, with
seven seeds failing and the best one passing by 1.4 MHz; the 83 to 96 MHz
figures recorded earlier were particular placements, not the design's margin.
The critical path was `r0` into the row pair at `maps_render.sv:173` -- a 32-bit
add, a compare and a mux -- feeding the `pf_row * level_w` multiply and the
fetch base address, all inside `S_PLAN`: two arithmetic operations sharing one
clock, 13.22 ns of a 13.47 ns period, with eighteen carry-chain steps and
2.57 ns of routing in it. An `S_ROWS` state now registers the row pair one cycle
before `S_PLAN` uses it, so each cycle holds one operation instead of both, for
the price of one clock in 1650 per line. The same eight seeds then give 82.02 to
92.67 MHz with **every seed passing**, so the worst placement anywhere still has
7.8 MHz of margin. `check_render` still matches its reference on all five
viewports, which is what says the extra cycle changed no pixel.

The first hardware capture also showed the levels
lifted and clipped at the top -- the sink reading full-range RGB as limited
range -- so the AVI InfoFrame now declares full range, and that build is on the
board. The declaration does not change what a capture of the output shows: the
levels still arrive lifted, because the capture path applies its own
limited-range expansion whatever the source declares. The display is the
authority for how the picture looks, not the capture, and a capture is only a
reliable measure of geometry and relative brightness. `docs/HANDOFF.md` holds the state, the decisions
and the next action; `docs/integration-blocker.md` holds the timing
measurements, the fix and the levers that were ruled out.

## Building

    tools/build_maps_core_open.sh
    tools/build_seeds.sh --range 1 8 -j 4     # or: tools/build_seeds.sh 1 4 7

Needs oss-cad-suite, the nextpnr-himbaechel fork built against a regenerated
GW5AST-138C database, and the apicula fork. The defaults are this machine's:

- `NEXTPNR_BUILD=/run/media/vash/GIT/Tang-Build/toolchain/nextpnr-mathieufro`
- `APICULA_FORK=/run/media/vash/GIT/apicula-mathieufro`

The flow refuses to pack a netlist with setup or hold violations, and one seed
says nothing about the design: `tools/build_seeds.sh` builds a set of them in
parallel, each in its own staged tree, and leaves one line per seed in
`build/seeds.txt` so the spread survives even if the run does not. Artefacts land
in `build/tinymaps/open-s<seed>/`, or `build/seed-<n>/open/` from the sweep, named
after their own sha256 prefix.

`fpga/tinymaps/tinymaps_top.sv` carries the renderer `maps_render.sv`, its row
adapter `maps_video_rd.sv`, the SDRAM engine `sdram_ctrl.sv` (vended from
TinyNES's `ahb_sdram.sv`, renamed only), the HDMI stage `maps_hdmi.sv` and the
load path: `maps_uart_rx.sv` and `maps_uart_tx.sv` on the BL616's link and
`maps_link_rx.sv` behind them. The viewport registers are constants and the
palette is still a grey ramp in fabric, so a loaded image is shown through that
ramp rather than in its own colours.

## Simulation

    tools/run_sim.sh                 # every sim/tb_*.sv
    tools/run_sim.sh tb_maps_link_rx

Verilator `--binary --timing`; each testbench prints `RESULT: PASS` or
`RESULT: FAIL` and the script's exit code follows it. `tb_maps_uart` carries
bytes both ways over the link's wire format, with jitter on every bit edge and a
framing error, and then sends the same bytes out through the transmitter and
back in through the receiver. Two testbenches only capture data, and their
captures are judged afterwards by a separate checker: `tools/check_render.py`
for the emitted pixels and `tools/check_tmds.py` for the coded TMDS stream.

## HDMI encoder

`fpga/tinymaps/hdmi/tmds_channel.sv` pipelines section 5.4.4.1: the coded byte
`q_m` is registered together with `mode`, `control_data` and `data_island_data`,
and the disparity decision is taken from the registered byte. The register is
what lets `hclk` close -- ABC had merged the serialiser's multiplexers into the
encoder's disparity path -- and it costs one pixel of latency, shared by every
mode so the picture does not shift against its own sync and guard bands.

The AVI InfoFrame declares full-range RGB (`RGB_QUANTIZATION_RANGE = 2'b01`,
set in `maps_hdmi.sv` and carried through `hdmi.sv` and `packet_picker.sv`,
whose defaults are unchanged). The first hardware capture is why: the sink read
the RGB as limited range, so index 236 arrived as 255 and everything above it
clipped to white. `sim/tb_avi_range.sv` builds the packet both ways and checks
the field by byte, since a field in the wrong bit position still looks set in
the source.

`sim/tb_hdmi_encode.sv` drives the three channels through every coding mode and
`tools/check_tmds.py` recomputes the stream, discovering the output delay by
alignment rather than assuming it. It reproduces the module's own coding
conventions and gates the stream as a regression check; it is not a conformance
claim, and the one known difference from a Figure 5-7 transcription is recorded
in `docs/integration-blocker.md`.

## Load receiver

`maps_link_rx` takes the BL616's command `0x07` payload stream after
`iosys_bl616`'s `0xAA` frame parser and runs TinyNES's load semantics with the
destination being an SDRAM byte address:

    header, 5 words little-endian
      0 magic 'TML1' (0x314c4d54)   1 SDRAM byte address (8-byte aligned)
      2 length                      3 image CRC-32 (complemented)
      4 header CRC-32 over the first 16 bytes (complemented)
    then ceil(length / 8192) blocks, each up to 8192 bytes + its CRC-32

Answered ACK 0x06 or NAK 0x15 then a letter: 'H' header CRC, 'C' block CRC,
'I' image CRC, 'T' timeout. A NAKed block is re-sent from its own address.

Command `0x1D` is the tile reply: one block of one tile, nine header bytes
(`u8 level`, `u16 tx`, `u16 ty`, `u16 offset`, `u16 count`, all little-endian),
then `count` bytes and a CRC-32, answered ACK or NAK `'D'`. `offset` and `count`
must be multiples of eight, which is what lets the pool be written in whole words
through the same port; the destination is the address the page table derives from
the coordinates plus `offset`, never an address the host names. The table is told
the tile is resident only when the block that ends it passes its CRC and the port
has drained. The pool is the four megabytes above the pack's 27.62,
`0x01C0_0000` to the top of the part: 64 slots of 64 KiB.

Command `0x1E` is one byte that says which source the picture is drawn from:
zero is the pack, which is what runs until a host says otherwise, and one is the
tile pool. It is answered ACK. The pool cannot answer itself, so streaming mode
before a tile server exists is an empty pool and a blank picture; that is why the
mode is the host's to choose and not a property of the bitstream.

The receiver parses the link's frames itself -- `0xAA len_hi len_lo cmd
payload`, the length big-endian counting the command byte and below 2048 -- and
takes the payload of command `0x07`. `maps_uart_rx` and `maps_uart_tx` carry the
2 Mbaud wire at 74.25 MHz, and the loader writes through `sdram_ctrl`'s A25
port, which the renderer never touches: the controller arbitrates and gives the
video line priority.

Loading an image from the host:

    tools/maps_test_image.py                 # work/test/test-image.bin
    tools/load_image.py work/test/test-image.bin

`load_image.py` asks the board whether its console is at a shell prompt, runs
`fpgapipe` to hand the console to the core, then sends the header and blocks,
framing everything and waiting for each answer. The test image is a 12 by 12
grid of flat cells stepping from white at the top left to black at the bottom
right, which the shipped viewport constants (768x768 level, 0.6 source pixels
per output pixel) draw as a staircase filling the line.

The palette arrives on command `0x08`, parsed by the same receiver:

    u16 start    first entry, 0-255        u16 count   entries that follow
    count * 3    R, G, B each              u32 crc     over the bytes above

Answered ACK, or NAK 'P' for a bad CRC. Entries are written as they arrive, so a
refused palette has already been applied and the sender re-sends it. The fabric
fills a grey ramp at power-on and the link owns the table afterwards.

    tools/load_palette.py                     # the pack's own 256 entries
    tools/maps_pack.py extract work/pack/phoenix-18km.tmpk 3
    tools/load_image.py work/test/level3.bin

The viewport -- which level, and where in it -- arrives on command `0x0A`:

    u32 level_base    u16 level_w, level_h    u32 step (Q16.16)
    u32 src_x0, src_y0 (Q16.16)               u32 crc

Answered ACK, or NAK `'V'` unless `0.25 < step <= 1` and the level fits in the
SDRAM; nothing is latched on a refusal. The range is the renderer's operating
limit and is enforced in the fabric, not trusted from the host.

    tools/load_pack.py                          # palette and all four levels
    tools/set_levels.py                         # the table the zoom crosses with
    tools/set_view.py --level 3                 # show one, at its own scale

`load_pack.py` puts 28 MiB in the SDRAM in about two and a half minutes and
`set_view.py` switches between the loaded levels with no reload, choosing a step
of 1.0 or, for a level narrower than the screen, enough magnification to fill
it -- 768 columns across 1280 is 0.6.

## Pan and zoom

The board's Bluetooth mouse and keyboard drive the view, over the same link:

- command `0x16` is the mouse -- `ff ff buttons dx dy wheel` -- and moves the
  view by whole 8-pixel nudges, the remainder kept for the next report; the
  wheel zooms.
- command `0x17` is the keyboard, the HID boot report.  Arrows pan 64 pixels,
  `=` and `-` zoom.  A boot keyboard reports state rather than events, so a held
  key is one report: the keys do not repeat.
- command `0x0B` loads the level table, `u8 count` then per level
  `{u32 base, u16 w, u16 h}` and a CRC.

`tools/read_status.py` asks the core what the renderer is being told: command
`0x0C` returns twenty-one raw bytes, the level address, size, step, origin and
the line engine's state.  A picture that freezes into one repeated row means a
zero level width, and a readback is the only way to see that from outside.

`maps_nav.sv` does the arithmetic.  Zooming is multiplicative: a turn multiplies
the step by about 1/1.078, nine steps to the octave, keeping the centre of the
screen on the same ground point.  When the step reaches 0.5 it crosses to the
next finer level and normalises to exactly 1.0, so the rounding never
accumulates; the coarsest level tops out at 1.0.  Because the pack's levels are
a factor of two apart in metres per pixel, a crossing is a doubling or halving
of the source coordinates and nothing else.

Below 0.5 the step is magnification rather than a finer level, and only the
finest level has no finer neighbour -- so that is where it is allowed, down to
0.25, four output pixels per source pixel.  The whole range is 32x: 16x across
the four levels and 2x more at the close end.  Nothing in it multiplies two
variables: the zoom factors are shifts and adds of the step.

A host viewport command replaces the view and clears any unapplied pan.  Both
writers go to a shadow, and the shadow is swapped in at the top of the vertical
blanking: a viewport change costs the renderer a blocking refetch of two rows,
about 2680 clocks against the 1650 a line has, so applying one mid-frame tore the
picture.

Not implemented yet: the loader has no idle timeout (the `TIMEOUT` parameter is
unused).

## Streaming tiles

A pool of 64 tiles sits above the pack, `0x01C0_0000` to the top of the part, and
the core can draw from it instead of from the pack. `tools/maps_pack.py tiles
--bits=8` builds the pack it reads: one 256-entry palette for the whole pack, the
same table the pixel path uses, and 64 KiB records; 28.44 MiB for the ground the
resident pack covers in 27.62, which is the whole reason for streaming.
`tools/serve_tiles.py` answers the core's requests from that pack over the BL616
pipe -- palette, then source switch, then `0x1D` blocks -- so a streaming test
needs nothing on the board but this bitstream.

A tile that is not in the pool is asked for by command `0x1C` and drawn meanwhile
from the level below, two output pixels per coarse pixel, sharpening when the tile
arrives. Nothing runs that way until a host says so with `0x1E`: with no answerer,
the pool is empty and so is the picture.

## Map packs

`tools/maps_pack.py` builds a pack from OpenTopoMap tiles.

    tools/maps_pack.py plan      # level table and SDRAM budget, no network
    tools/maps_pack.py fetch     # populate ~/.cache/tinymaps/tiles
    tools/maps_pack.py pack      # build work/pack/phoenix-18km.tmpk
    tools/maps_pack.py verify <pack>
    tools/maps_pack.py preview <pack>

A pack holds four levels of one 18.4 km square, finest first, as 8-bit indices
into one shared 256-entry palette, every level cut to a single shared origin:

| level | zoom | merc m/px | raster | size |
|---|---|---|---|---|
| L0 | z15 | 4.777 | 4608x4608 | 20.25 MiB |
| L1 | z14 | 9.555 | 2304x2432 | 5.34 MiB |
| L2 | z13 | 19.109 | 1152x1216 | 1.34 MiB |
| L3 | z12 | 38.219 | 832x864 | 0.69 MiB |

27.62 MiB total, 86.3% of the dock's 32 MiB SDRAM.

Pack layout, little-endian:

    0    u32  magic 'TMPK'
    4    u16  version = 1
    6    u16  level count
    8    u32  palette offset
    12   u32  palette length
    16   u32  total bytes
    20   u32  header CRC-32 (over the header with this field zeroed,
                             plus the level table and the palette)
    24   u8   name[32]
    56   level table, 40 bytes each:
           u32 data offset, u32 width, u32 height, u32 m/px Q16.16,
           u32 zoom, i32 origin 3857 x, i32 origin 3857 y,
           u32 tiles x, u32 tiles y, u32 raster CRC-32
    then the palette, then the rasters back to back.

Origins are the EPSG:3857 metres of the level's pixel (0,0). **All four levels
carry the same origin**, which is the finest level's tile corner, and that is a
requirement rather than a coincidence: the navigation crosses a level by
doubling or halving the source coordinates, which is only true when every level
puts its pixel (0,0) on the same ground point. Cutting each level on its own
tile grid instead leaves the four corners up to a couple of hundred pixels
apart, and the picture then jumps at every crossing -- the level table the
fabric is given carries no origin, so it cannot correct for it.

So `levels()` takes the finest level's corner as the shared origin and crops
every level's mosaic to begin there. The offsets are exact whole pixels of each
coarse grid, because a level's pixels are a power-of-two subdivision of the same
ground, so nothing is resampled: every pixel kept is the tile's own. A level
that would be left narrower than 640 px by the crop gains a ring of tiles on the
right and bottom, because 640 is what a screen at step 0.5 shows and a crossing
lands on a step of 0.5. `maps_pack.py verify` fails a pack whose levels disagree
about the origin, and `tools/load_pack.py` refuses to send one.

The levels therefore cover L0's ground and, for the coarser ones, more of it --
32 km across for L3 against L0's 22 -- but not the same rectangle, which cannot
be helped: a level must be at least 640 px wide to fill the screen, and the
common rectangle at z12 is only 576. Panning to the outer margin of a coarse
level and zooming back in clamps at the finer level's edge there.

## Renderer

`maps_render` draws one output line from one source row, with the viewport in
the level's own pixel space (`src_x0`, `src_y0`, `step_x`, `step_y`, Q16.16).
A row window is fetched into block RAM as 16-bit entries of two adjacent 8-bit
pixels and each output pixel costs one block RAM read plus a 256-entry palette
lookup. `tools/check_render.py` recomputes what the testbench ran from the
parameters it wrote out and compares every pixel.

Resampling is bilinear, with a nearest path for comparison. Three row buffers
are kept: two are read for the current line and the third is prefetched during
it. The testbench checks `fetch_count`, which exposes whether row reuse and the
overlapped prefetch are actually happening rather than silently falling back.

With `TILED` the line may also be drawn from the level below, which is what a
tile that has not arrived looks like: the coarse pass takes the row, the window's
first entry and the pixel's own position as the fine ones halved, so two output
pixels share one coarse pixel and nothing in the pixel pipeline changes. A buffer
remembers which level it came from, and a line only mixes rows that agree, so a
picture is never half sharp and half soft. After `TILE_RETRY` clocks the epoch
ends, the next line asks for the view's own level again, and the picture sharpens
when that fetch lands.

`step_x` and `step_y` are source pixels per output pixel, so **magnifying means
step below 1**. The level selector must keep them in `(0.5, 1]`: above 1 a source
row can advance by two per output line, consecutive line pairs share no row, and
no rotation is possible. That is a level-selection rule, not a renderer bug.

What the fetch counter says:

- `step_y = 0.750` (bilinear): 38 fetches for 48 lines. Fewer than one per line,
  because at magnification the row sometimes does not advance at all.
- `step_y = 1.000` (nearest): 50 fetches for 48 lines against 49 ideal.
- `step_y` 1.500, 1.750 and 1.990: 96, 120 and 144. Correct output, but two per
  line, so the rotation never engages. Those steps are outside the operating
  range; a level selector that kept them there would be misconfigured, and the
  renderer degrades to correct-but-slow rather than wrong.

In range, a line costs at most one row fetch of SPAN = 1284 entries, one entry
per cycle, overlapped with the 1280 emits, inside the 1650 clocks a 720p line
has. That is the real-time budget and it is met by construction; what is not yet
measured is whether the SDRAM delivers a row in 1284 cycles, which is
integration's question.

## Attribution

The pack is built from OpenTopoMap tiles. A shipped core or pack must carry:
"(c) OpenStreetMap contributors, SRTM | Map style (c) OpenTopoMap (CC-BY-SA)".
OpenTopoMap tiles are CC-BY-SA 4.0 and the underlying data is ODbL 1.0. The tile
cache is not part of this repository and the served tiles are not redistributed
here.

## Licence

GPL-3.0-only. `fpga/tinymaps/hdmi/` and `pll/` derive from nestang by
nand2mario (GPL-3.0), and the open-flow scripts derive from TinyTang's
`tools/desktop_open`. The pack builder `tools/maps_pack.py` is MIT.
