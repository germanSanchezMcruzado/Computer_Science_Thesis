# 16-bit CPU in Logisim

A 16-bit CISC processor built gate by gate in a logic circuit simulator, with its own instruction set, a microprogrammed control unit, an assembler and a set of programs that run on it.

Final thesis in Computer Engineering — Universidad San Jorge, Zaragoza, June 2023.
**[Read the thesis (PDF, 84 pages, English)](ComputerScienceThesisGermanSanchez_signed.pdf)**

![Top-level CPU datapath](docs/img/cpu-datapath.png)

## Overview

The processor follows a Von Neumann organisation: ALU, control unit, main memory and I/O, connected by 16-bit data and address buses and a 32-bit control bus. Every logic block was wired by hand; only generic primitives such as multiplexers, decoders and registers come from the simulator's library.

It was built twice — once with a full set of logic gates, once using NAND gates only — to compare gate count and propagation delay. The NAND version needs roughly 50% more gates, which is the trade-off accepted in fabrication for the convenience of a single universal gate.

| | |
|---|---|
| Architecture | 16-bit CISC, Von Neumann, big-endian |
| Buses | 16-bit data and address · 32-bit control |
| Registers | 16 general purpose (R0–R15), plus ACC, PC, IR, MAR, MBR, RSP and status |
| Instruction format | `[15:8]` opcode · `[7:4]` R1 · `[3:0]` R2; 32-bit forms carry a 16-bit operand |
| Instruction set | 76 mnemonics — arithmetic and logic, MOV (including register-indirect), CMP, conditional jumps, CALL/RET, PUSH/POP, IN/OUT |
| ALU | 14 operations, accumulator, comparison and overflow flags |
| Control unit | Microprogrammed, ROM bank, 4-phase sequencer |
| Memory | 2¹⁶ × 16-bit words |
| I/O | Port-mapped: buttons, hex display, terminal |
| Scale | ≈4,000 transistors, ≈6,000 in the NAND version; 2–4 kHz clock |

## Design

Each layer is assembled from the one below it. A 16-bit bitwise operation is sixteen gates in parallel; adders, subtractors, shifters and comparators are built the same way, from half and full adders up.

<table>
<tr><td width="50%"><img src="docs/img/and16.png" alt="16-bit AND"></td>
    <td width="50%"><img src="docs/img/alu.png" alt="16-bit ALU"></td></tr>
<tr><td><em>16-bit AND, gate by gate.</em></td>
    <td><em>ALU: every operation computes, a multiplexer selects.</em></td></tr>
</table>

The ALU is then wrapped behind its operand registers, accumulator and control lines, and the sequencer counts the four phases of every instruction — fetch, decode, execute, store.

<table>
<tr><td width="50%"><img src="docs/img/alu-module.png" alt="ALU module"></td>
    <td width="50%"><img src="docs/img/sequencer.png" alt="4-bit sequencer"></td></tr>
<tr><td><em>ALU module as the datapath sees it.</em></td>
    <td><em>4-bit phase sequencer.</em></td></tr>
</table>

The register bank holds sixteen 16-bit registers behind an address decoder for writes and a multiplexer for reads. Only one register is reachable per cycle, which is why an instruction with two register operands takes several microinstructions.

![Register bank](docs/img/register-bank.png)

### Control unit

The control unit turns an opcode and a phase into the 32-bit control word that drives everything else. A bank of ROMs resolves it: one maps the opcode to the start of its microroutine, one holds the ~172 microinstructions, one translates the opcode into an ALU operation, and two resolve jump conditions and directions. An offset register walks through the microroutine, so each instruction takes as many cycles as it needs.

![Control unit](docs/img/control-unit.png)

Four signals leave the unit: the control word itself, the ALU operation code, the peripheral control lines, and a jump-enable produced by matching the requested condition against the live comparison flags.

## Assembler

Writing programs as hexadecimal was impractical, so the repository includes a small assembler (Python, Jupyter notebook). The language has comments, constants and labelled sections; the assembler resolves them, encodes each instruction, splits 32-bit forms into two words and emits a Logisim memory image.

```asm
$port 6
#sectionStart
MOV R0 $port
MOV R1 $h
OUT R0 R1
JMP #sectionStart
```

## Programs

Four programs ship with the project: a hello world over the terminal, a recursive `CALL`/`RET` test that exercises the stack, a button-driven I/O test, and an elevator controller of about 340 lines — five floors, a call queue held in RAM through pointers, a state machine for the cabin and door, and output to both displays.

## Gallery

Figures from the thesis, showing the machine and its tooling in use.

<table>
<tr><td width="50%"><img src="docs/img/thesis/elevator-running.png" alt="Elevator program running"></td>
    <td width="50%"><img src="docs/img/thesis/hello-world.png" alt="Hello world on the terminal"></td></tr>
<tr><td><em>Elevator controller running, state on the LCD.</em></td>
    <td><em>Hello world looping on the terminal.</em></td></tr>
<tr><td><img src="docs/img/thesis/button-test.png" alt="Button test"></td>
    <td><img src="docs/img/thesis/stack-call.png" alt="Recursive call result"></td></tr>
<tr><td><em>A button press driving the hex display.</em></td>
    <td><em>Result of the recursive multiply, left in the registers.</em></td></tr>
<tr><td><img src="docs/img/thesis/assembler-output.png" alt="Assembler output"></td>
    <td><img src="docs/img/thesis/ram-program.png" alt="Program loaded in RAM"></td></tr>
<tr><td><em>The assembler emitting a memory image.</em></td>
    <td><em>The same program loaded into RAM.</em></td></tr>
<tr><td><img src="docs/img/thesis/microprogram-rom.png" alt="Microprogram ROM"></td>
    <td><img src="docs/img/thesis/control-signals.png" alt="Control signal map"></td></tr>
<tr><td><em>Microcode as stored in the control unit ROM.</em></td>
    <td><em>The control signal map.</em></td></tr>
</table>

## Repository

```
├── ComputerScienceThesisGermanSanchez_signed.pdf   Full thesis
├── docs/img/                                       Figures used in this README
└── CodigoPFGInformatica/CodigoPFGInformatica/
    ├── Prototipo/
    │   ├── 16BitCPU_V01/          Logisim circuits
    │   │   ├── 16BitCPU_V01.circ         top level: datapath, sequencer, ALU module
    │   │   ├── 16BitALU_V01.circ         ALU, adders, shifters, comparators (gate and NAND)
    │   │   ├── 16BitCU_V01.circ          control unit
    │   │   ├── 16BITRegistersBank_V01.circ
    │   │   ├── 16BitRAM_V01.circ
    │   │   └── 16BitInputs_V01.circ      I/O module and peripheral interfaces
    │   └── Imagenes/              Memory images
    │       ├── CU/                microcode, ALU and jump tables
    │       └── RAM/Programs/      assembled programs
    ├── Python/
    │   ├── AssemblyAnalyser.ipynb        the assembler
    │   ├── assemblerPnemonicsV4.csv      mnemonic and opcode table
    │   └── Inputs/                       program sources
    ├── Excels/                    ALU opcodes, control signals, microprogram
    └── Meetings.pdf               supervision log
```

## Running it

1. Install Logisim (2.7.1 or Logisim-Evolution).
2. Open `Prototipo/16BitCPU_V01/16BitCPU_V01.circ`; the other `.circ` files load as libraries, so keep the folder intact.
3. Load the control unit ROMs from `Prototipo/Imagenes/CU/ADD-RET/`.
4. Load a program from `Prototipo/Imagenes/RAM/Programs/` into the RAM module.
5. Start the clock and use the buttons, hex display and terminal.

For a new program, put a `.txt` in `Python/Inputs/`, point the last cell of the notebook at it, and load the resulting image into RAM.

## Limitations

There is no pipelining, cache, floating point or multiple cores. Not every mnemonic in the instruction table was microprogrammed: the register-to-register forms cover the same ground, and some literal and memory variants were left designed but unimplemented. There is a stack pointer but no base pointer, which limits passing parameters on the stack.
