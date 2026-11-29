---
project: pcb-design-kit
title: "Reusable circuit blocks"
order: 16
date: 2026-11-21
summary: "A public library of circuit blocks, each one a drawn KiCad sheet and a 4-layer layout, paired with a Python (SKiDL) module and checked against it. The first is the 802.3bt PoE front end, now rated for 90 W continuous."
status: published
---

Some circuits get drawn again on every board: a PoE front end, a buck converter, a USB port. The
blocks library keeps one checked copy of each. A board takes the block, and records which version
it took. It doesn't redraw the circuit from a reference design.

The library is public, under a permissive open-hardware licence:
[github.com/JeffBasso/pcb-blocks](https://github.com/JeffBasso/pcb-blocks) (CERN-OHL-P-2.0).

## What a block is

Each block comes in two forms that have to agree, plus a layout:

| Part | What it is |
|---|---|
| The drawn sheet | A KiCad schematic sheet, also published as a KiCad **design block**, so it can be placed from the Design Blocks panel |
| The layout | The block's own PCB, saved into the design block too, so a board can bring the parts across already placed and routed |
| The Python module | A SKiDL `@subcircuit` with the block's ports as arguments: the checked list of parts and nets |
| A test harness | A small project that wires the ports to named nets, so the two forms can be compared |
| `BLOCK.md` | What it is, its ports and ratings, the sources it draws on and their licences, and where it has been proven |
| `BRINGUP.md` | Measurements from built boards. It stays empty until a board is built and tested |

A parity check compares the drawing's netlist with the Python's, part by part and net by net. A
block only lands when that check reports zero differences, the junction check and KiCad's ERC are
clean, the saved design block matches the test project's board, and the drawing and the Python
changed in the same commit.

## The first block: an 802.3bt PoE front end

`poe_pd` is the powered-device side of a PoE port, from the magnetics' centre taps to the load's
input. It was first cut out of the Ion amp board's PoE and power sheet. On November 19 it was
redone for the worst case: **90 W continuous at the PD**, the full Class 8 budget arriving on a
short cable, not the 71.3 W the standard guarantees at the PD. Rev B is:

- an LT4321 ideal-diode bridge with eight PSMN040-100MSE FETs, so 2-pair and 4-pair switches both
  work without diode drops;
- an input common-mode choke, with a TVS and a small capacitor at each IC;
- an LT4294 PD controller strapped for **Class 8** (per its datasheet's classification table),
  driving a PSMN040-100MSE hot-swap FET whose gate capacitor sets the inrush;
- the T2P power-grant output carried across the isolation barrier by one optocoupler, so the
  firmware can read what the switch actually granted.

`BLOCK.md` has a firmware section that matters as much as the schematic. The block asks for Class 8,
but the switch decides. Whatever reads the grant has to keep the load inside it, because
nothing in the hardware stops the converter from drawing more. The LT4294 also has no current
limit beyond inrush, so a board that splits the supply into several outputs has to limit each one
itself.

The block now has a **54 x 40 mm, 4-layer layout**, written entirely by script with KiCad's Python
interface, and DRC-clean in the block's test project. Each FET's copper was sized from Nexperia's
thermal application note: every FET stays at or under 110 C at 50 C air on the four layers, and
under the 120 C FR4 limit even if the inner layers gave nothing. A board that places the block gets
the layout as one group, matched to its footprints by reference.

The block's status says it plainly: **drawn, parity-checked and laid out, not yet bench-proven**,
and no compliance certification is claimed. It becomes "proven" only when `BRINGUP.md` has
measurements from the built amp board.

## How a board uses a block

The kit installs the library next to the workspace and adds it to KiCad's design-block, symbol and
footprint tables, so a board session can:

1. place the block from the Design Blocks panel as its own sheet;
2. copy the block's Python into the board's own `src/blocks/`, with a first line naming the
   library commit it came from;
3. call it from the board's Python, and run the parity check on that sheet.

Boards pin to a commit. A later change in the library never changes a board that already took the
block. Blocks get version tags once they are bench-proven.

The Ion amp board was the first to do this, when its whole schematic was backported to Python (see
Project Ion's Gate 3 chapter). The block's layout comes across too, and the board keeps its own
isolation barrier: the block's keep-out band has to line up with the board's moat.

## Two ways to do it

Keeping rev A was the cheap option, and a strong one: one chip does detection, classification and
the hot-swap FET, which means fewer parts and a smaller drawing. It lost on the numbers. At 90 W the
chip's current rating was 94% used and the Schottky bridge reached 173 C, so Jeff chose the two-chip
design with FET bridges, whose losses are small enough for copper alone to carry.

## Adding a block

A block starts life on a real code-first board, and the library's rule is that it should be proven
there (bench measurements) before it is cut out. The first block was cut early, from a reviewed but
not yet built board, and says so in its status:

1. A board's sheet is drawn and at parity zero with its Python.
2. A small tool cuts the sheet out of the board's schematic and writes the test project's top sheet.
   It refuses an unclean cut, for example a wire that leaves the sheet without a port.
3. The board's module becomes the block's module, the drawn sheet is copied into the design-block
   library, and the block's check script runs until every block passes.
4. `BLOCK.md` and `BRINGUP.md` are written, and the block lands through a pull request.

## What went wrong

Two things, both caught by the numbers and not by the parity check.

The first was the power class. The amp board's drawing was still strapped for Class 6 when the
block was cut. The block moved to Class 8 when its power negotiation rules were written up, and
the board drawing got an issue to match. Parity can't catch a mistake like that: the drawing and
the Python agreed on the wrong value.

The second was rev A itself. Rated honestly at 90 W, the TPS2373-4 came out at 94% of its current
rating and the Schottky bridge at 173 C on the worst pair set. Jeff picked the LT4294 and LT4321 pair
over keeping rev A and bolting on heat sinking, and a 2-layer layout, 130 x 74 mm, shrank to 54 x
40 mm on four layers. Even that first 2-layer thermal table was wrong: it added the top and bottom
copper and read the sum on the 2 oz curve, counting the copper twice. Read correctly, its worst FET was
at 122 C. Freerouting was tried on the LT4321's signals and dropped, because it left unrouted runs
and its own clearance violations, so every track in the block is written in the script.

## What's next

The amp board's other stages (the bucks, the forward converter, the amplifier channels) are
candidates once the board has been built and measured. The first block becomes "proven" at the amp
board's bring-up. A planned PoE wall power jack, with 3.3, 5, 12 and 24 V outlets and a limit on each
output, would be the first board to reuse it outside Ion.
