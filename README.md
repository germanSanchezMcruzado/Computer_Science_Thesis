# 16-bit CPU in a Logic Circuit Simulator

Bachelor's final thesis in Computer Engineering — **Universidad San Jorge** (Zaragoza, June 2023).
Author: Germán Sánchez · Supervisor: Gabriel Mariano Marro.

A complete 16-bit CISC processor designed and built **from scratch** in [Logisim](http://www.cburch.com/logisim/): custom ISA, microprogrammed control unit, hand-wired ALU, memory and I/O, plus a Python assembler and a set of demo programs — including an elevator controller running on the simulated machine.

---

## What it is

A Von Neumann–inspired 16-bit machine where every logic block was designed by hand (only generic primitives such as multiplexers, decoders and registers come from the simulator's library). Two complete variants were built: one with a full set of logic gates and one using **NAND gates only**, to compare gate count, cost and propagation delay — the approach used in real industrial fabrication, where a single universal gate simplifies manufacturing.

| | |
|---|---|
| Architecture | 16-bit CISC, Von Neumann, big-endian |
| Data / address bus | 16-bit · Control bus 32-bit |
| Registers | 16 general purpose (R0–R15) + ACC, PC, IR, MAR, MBR, RSP, status |
| Instruction format | `[15:8]` opcode · `[7:4]` R1 · `[3:0]` R2 — 32-bit forms carry a 16-bit operand |
| ISA | 76 mnemonics: arithmetic/logic, MOV (incl. register-indirect), CMP, 14 conditional jumps, CALL/RET, PUSH/POP, IN/OUT |
| ALU | 14 operations, accumulator + flags (zero, carry, overflow, comparison) |
| Control unit | Microprogrammed, 3 ROMs, 4-phase sequencer (fetch / decode / execute / store) |
| Memory | 2¹⁶ × 16-bit words |
| I/O | Port-mapped: buttons, hex display, TTY terminal |
| Scale | ≈4,000 transistors (mixed gates) vs ≈6,000 (NAND-only), 2–4 kHz clock |

### Control unit

The core of the design. Three ROMs cooperate to turn an opcode into a 32-bit control word: one maps the opcode to the base address of its microroutine, one stores the ~172 microinstructions themselves, and one translates the opcode into the matching ALU operation code. An offset register advances through the microroutine while a 4-bit sequencer drives the CPU phase, so each instruction consumes as many cycles as its microprogram requires — the defining trait of a CISC implementation.

### Assembler toolchain

Hand-writing hexadecimal into RAM proved unworkable, so the project includes a Python assembler (Jupyter notebook) for a small custom assembly language supporting comments (`//`), constants (`$name value`), and labels/sections (`#section`). It resolves symbols and section addresses, matches each line against the mnemonic table, encodes operands, splits 32-bit instructions into two words, and emits a Logisim `v2.0 raw` image ready to be loaded into the RAM module.

```asm
$port 6
#sectionStart
MOV R0 $port
MOV R1 $h
OUT R0 R1
JMP #sectionStart
```

### Demo programs

* **Hello world** — character output through the terminal interface.
* **Recursive CALL test** — exercises the stack, `CALL` and `RET`.
* **Button / I/O test** — polls a peripheral port and drives a display.
* **Elevator controller** (~340 lines) — 5 floors, 6 buttons, hex display and LCD. Implements a state machine (idle / up / down / waiting), a call queue stored dynamically in RAM via pointers, and door handling. Built as proof that the CPU is a general-purpose machine.

---

## Repository layout

```
├── ComputerScienceThesisGermanSanchez_signed.pdf   Full thesis (84 pages, English)
└── CodigoPFGInformatica/CodigoPFGInformatica/
    ├── Prototipo/
    │   ├── 16BitCPU_V01/          Logisim circuits
    │   │   ├── 16BitCPU_V01.circ         top level: datapath, sequencer, ALU module
    │   │   ├── 16BitALU_V01.circ         ALU + adders, shifters, comparators (gate & NAND)
    │   │   ├── 16BitCU_V01.circ          microprogrammed control unit
    │   │   ├── 16BITRegistersBank_V01.circ
    │   │   ├── 16BitRAM_V01.circ
    │   │   └── 16BitInputs_V01.circ      I/O module and peripheral interfaces
    │   └── Imagenes/              ROM/RAM images (Logisim v2.0 raw)
    │       ├── CU/                microcode, ALU and jump code tables per CU revision
    │       └── RAM/Programs/      assembled demo programs
    ├── Python/
    │   ├── AssemblyAnalyser.ipynb        the assembler
    │   ├── assemblerPnemonicsV4.csv      mnemonic ↔ opcode table (V1–V4 history)
    │   └── Inputs/                       assembly source of the demo programs
    ├── Excels/                    ALU opcodes, control signals, microprogram, estimation
    └── Meetings.pdf               supervision log
```

## Running it

1. Install Logisim (2.7.1 or Logisim-Evolution).
2. Open `Prototipo/16BitCPU_V01/16BitCPU_V01.circ` — the companion `.circ` files are loaded as libraries, so keep the folder intact.
3. Load the control unit ROMs from `Prototipo/Imagenes/CU/ADD-RET/` (microcode, instruction positions, ALU and jump code tables).
4. Load a program image from `Prototipo/Imagenes/RAM/Programs/` into the RAM module.
5. Enable the clock and interact through the buttons, hex display and terminal.

To assemble your own program, drop a `.txt` into `Python/Inputs/`, point the last cell of `AssemblyAnalyser.ipynb` at it, and paste the resulting hex string into RAM.

## Known limitations

No pipelining, cache, floating point or multi-core — out of scope for a simulator at a few kHz. Not every mnemonic in the ISA table was microprogrammed: register-to-register forms cover the expressive range, and the literal/memory variants of some arithmetic instructions were left as designed-but-unimplemented. There is also no base pointer, only a stack pointer, which limits parameter passing on the stack.

## Skills demonstrated

Computer architecture · digital logic design · microprogramming · ISA design · assembler and toolchain development · low-level programming · Python · technical documentation.
