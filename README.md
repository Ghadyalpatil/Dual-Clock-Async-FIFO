# Dual-Clock Asynchronous FIFO

A parameterized **dual-clock (asynchronous) FIFO** in Verilog. Data is written on one clock and read on another, unrelated clock, which makes this the standard building block for a **clock-domain crossing (CDC)**.

This repo is a standalone project with its own RTL, testbench and results. It will later be used inside my [Pipelined RISC-V CPU](https://github.com/Ghadyalpatil/Pipelined-RISC-V-CPU) as the buffer between the CPU clock and a UART running on its own clock.

> **Status:** planning. The README describes the design and the plan; RTL and testbench come next.

---

## Why an async FIFO?

When two blocks run on different clocks, you cannot pass a multi-bit value straight across. The receiving flip-flops may sample it while it is changing, which leads to **metastability** and to reading a mix of old and new bits. An async FIFO solves this by:

1. Storing data in a dual-port memory (write side and read side each use their own clock).
2. Passing only the **pointers** across the boundary, and doing it safely.

## Architecture

```
          write clock domain (wclk)          |          read clock domain (rclk)
                                             |
 wdata ──►┌──────────────┐                   |
 winc  ──►│  Dual-port   │──────────────────────────────────────────────► rdata
          │  memory      │◄─────────────── raddr ────────────────────────┐
          └──────▲───────┘                   |                           │
                 │ waddr                     |                           │
          ┌──────┴───────┐   wptr (Gray)     |   ┌───────────────┐       │
          │ Write ptr &  │──────────────────────►│ 2-FF sync     │──┐    │
 wfull ◄──│ full logic   │                   |   │ (to rclk)     │  │    │
          └──────▲───────┘                   |   └───────────────┘  ▼    │
                 │   ┌───────────────┐       |                ┌──────────┴───┐
                 └───│ 2-FF sync     │◄──────────────────────│ Read ptr &   │◄── rinc
                     │ (to wclk)     │  rptr (Gray)          │ empty logic  │──► rempty
                     └───────────────┘       |                └──────────────┘
```

### Key ideas

| Piece | What it does | Why |
|---|---|---|
| **Binary + Gray pointers** | Each side keeps a binary pointer (to address memory) and a Gray-code copy (to send across). | In Gray code only **one bit changes per increment**, so even if the other side samples mid-change, it sees either the old or the new value, never garbage. |
| **Extra pointer bit** | Pointers are `ADDR_WIDTH + 1` bits wide. | The extra MSB tells "full" (wrapped once more than the reader) from "empty" (same position). |
| **2-FF synchronizers** | Each Gray pointer passes through two flip-flops clocked by the other domain. | Gives a metastable first flop a full cycle to settle before the value is used. |
| **Empty logic** (read domain) | `rempty` when the next read Gray pointer equals the synchronized write pointer. | Computed in the read domain so it de-asserts safely. |
| **Full logic** (write domain) | `wfull` when the next write Gray pointer equals the synchronized read pointer with the **top two bits inverted**. | That is the Gray-code form of "same address, one lap ahead". |
| **Pessimistic flags** | Full/empty may stay asserted a couple of cycles longer than needed. | That is safe: the FIFO never overflows or underflows; it only waits a little. |

### Planned parameters and ports

```verilog
module async_fifo #(
    parameter DATA_WIDTH = 8,   // bits per entry
    parameter ADDR_WIDTH = 4    // depth = 2**ADDR_WIDTH (16 entries)
) (
    // write side
    input  wire                  wclk,
    input  wire                  wrst_n,
    input  wire                  winc,    // write enable
    input  wire [DATA_WIDTH-1:0] wdata,
    output wire                  wfull,
    // read side
    input  wire                  rclk,
    input  wire                  rrst_n,
    input  wire                  rinc,    // read enable
    output wire [DATA_WIDTH-1:0] rdata,
    output wire                  rempty
);
```

Possible extras once the basics pass: `almost_full` / `almost_empty` flags and a word-count output on each side.

## Folder layout (planned)

```
Dual-Clock-Async-FIFO/
├── rtl/          # synthesizable Verilog
│   ├── async_fifo.v        # top level
│   ├── fifo_mem.v          # dual-port memory
│   ├── sync_2ff.v          # 2-flip-flop synchronizer
│   ├── wptr_full.v         # write pointer + full flag
│   └── rptr_empty.v        # read pointer + empty flag
├── tb/           # testbenches
│   └── tb_async_fifo.v     # random writes/reads, unrelated clocks, scoreboard
├── sim/          # run scripts (Windows .bat and Makefile)
├── docs/         # waveforms, diagrams, results
├── lessons/      # step-by-step teaching notes, one per change
└── README.md
```

## Verification plan

- Write and read clocks with unrelated periods (for example 10 ns and 17 ns), then swapped so each side is faster in turn.
- Random `winc` / `rinc` traffic, with a scoreboard (a reference queue) that checks every word comes out in order and uncorrupted.
- Directed tests: fill until `wfull`, drain until `rempty`, write while full (must be ignored), read while empty (must be ignored), reset in the middle.
- Waveforms dumped to VCD for viewing in GTKWave.

## Simulating on Windows

You need **Icarus Verilog** (`iverilog`, `vvp`) and **GTKWave**. Either option works:

**Option A: OSS CAD Suite (recommended)**
1. Download the latest `oss-cad-suite-windows-x64-*.exe` from <https://github.com/YosysHQ/oss-cad-suite-build/releases>.
2. Run it to extract, for example to `C:\oss-cad-suite`.
3. Open a terminal and run `C:\oss-cad-suite\environment.bat` (Command Prompt) or `. C:\oss-cad-suite\environment.ps1` (PowerShell). This puts `iverilog`, `vvp`, `gtkwave` and `yosys` on your PATH for that window.

**Option B: Icarus installer**
Install from <https://bleyer.org/icarus/> and tick "Add executable folder(s) to the user PATH" (GTKWave is included).

**Run the testbench** (once the RTL is in):
```bat
iverilog -g2012 -o sim\async_fifo.vvp rtl\*.v tb\tb_async_fifo.v
vvp sim\async_fifo.vvp
gtkwave async_fifo.vcd
```

## Integration with the Pipelined RISC-V CPU

The CPU core runs on one clock, so the FIFO is not used inside the pipeline. It sits at the edge, where the CPU talks to a peripheral on a different clock:

```
 RISC-V CPU (clk_cpu) ──store──► UART TX register ──► [async FIFO] ──► UART TX (clk_uart) ──► pin
 RISC-V CPU (clk_cpu) ◄──load─── UART RX register ◄── [async FIFO] ◄── UART RX (clk_uart) ◄── pin
```

Plan:
1. Finish and verify this FIFO on its own (this repo).
2. Add it to the CPU repo as a **git submodule**, so there is only one copy of the code:
   ```bash
   git submodule add https://github.com/Ghadyalpatil/Dual-Clock-Async-FIFO.git ip/async_fifo
   ```
3. Build a **memory-mapped UART** in the CPU repo: a store to the TX data address pushes a byte into the TX FIFO, and status bits (FIFO full/empty) are readable by a load.
4. Write a small RISC-V program that prints "Hello" over the UART, and check it in simulation, then on an FPGA.

## References

- Clifford E. Cummings, *Simulation and Synthesis Techniques for Asynchronous FIFO Design*, SNUG 2002. The classic paper this design follows.
- Clifford E. Cummings, *Clock Domain Crossing (CDC) Design & Verification Techniques Using SystemVerilog*, SNUG 2008.

## License

MIT (to be added).
