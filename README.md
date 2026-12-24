![RV32I CPU](./banner.png)

# RV32I Single-Cycle CPU in SystemVerilog

A 32-bit single-cycle RISC-V CPU that runs 9 RV32I instructions. I first built the datapath as a schematic in Logisim, then wrote it as SystemVerilog RTL and tested it with self-checking testbenches.

- **Design:** 10 SystemVerilog modules, integrated in one top-level CPU
- **Verification:** 3 self-checking testbenches, including a top-level test that runs a RISC-V program
- **Tools:** SystemVerilog, QuestaSim, Intel Quartus Prime, Logisim

**Contents:** [Datapath](#datapath) · [Instructions](#supported-instructions) · [Control](#control-signals) · [Example](#example-how-beq-runs) · [Design decisions](#design-decisions) · [Verification](#verification) · [How to run](#how-to-run) · [Next steps](#limitations-and-next-steps)

## Datapath

![CPU datapath in Logisim](./datapath.png)

Every instruction completes in one clock cycle:

1. **Fetch:** the PC addresses the instruction memory.
2. **Decode:** the instruction is split into fields, the control units set the control signals, and the immediate generator builds the 32-bit immediate.
3. **Execute:** the ALU works on two registers, or on a register and the immediate.
4. **Memory:** LW reads the data memory and SW writes it.
5. **Write-back:** the ALU result, the loaded word or `PC + 4` is written to the destination register, and the PC moves to the next instruction.

| File | Role |
|---|---|
| [`cpu_top.sv`](CPU-RTL/RTL/cpu_top.sv) | Top level: connects the datapath and control |
| [`program_counter.sv`](CPU-RTL/RTL/program_counter.sv) | Holds the PC and selects the next address |
| [`instruction_memory.sv`](CPU-RTL/RTL/instruction_memory.sv) | 256-word instruction memory |
| [`instruction_splitter.sv`](CPU-RTL/RTL/instruction_splitter.sv) | Splits the instruction into its fields |
| [`main_control.sv`](CPU-RTL/RTL/main_control.sv) | Generates control signals from the opcode |
| [`alu_control.sv`](CPU-RTL/RTL/alu_control.sv) | Selects the ALU operation |
| [`immediate_generator.sv`](CPU-RTL/RTL/immediate_generator.sv) | Builds sign-extended I, S, B and J immediates |
| [`registerfile.sv`](CPU-RTL/RTL/registerfile.sv) | 32 registers, two read ports, one write port |
| [`ALU.sv`](CPU-RTL/RTL/ALU.sv) | ADD, SUB, AND, OR |
| [`data_memory.sv`](CPU-RTL/RTL/data_memory.sv) | 256-word data memory |

## Supported instructions

| Instruction | Format | Operation |
|---|---|---|
| ADD | R | rd = rs1 + rs2 |
| SUB | R | rd = rs1 - rs2 |
| AND | R | rd = rs1 & rs2 |
| OR | R | rd = rs1 \| rs2 |
| ADDI | I | rd = rs1 + immediate |
| LW | I | rd = memory[rs1 + immediate] |
| SW | S | memory[rs1 + immediate] = rs2 |
| BEQ | B | if rs1 == rs2, PC = PC + immediate |
| JAL | J | rd = PC + 4, PC = PC + immediate |

## Control signals

The main control unit decodes the opcode into these signals. A dash means the value does not matter for that instruction.

| Instruction | RegWrite | ALUSrc | MemRead | MemWrite | Branch | Jump | ResultSrc | ImmSel | ALUOp |
|---|---|---|---|---|---|---|---|---|---|
| R-type | 1 | 0 | 0 | 0 | 0 | 0 | 00 | - | 10 |
| ADDI | 1 | 1 | 0 | 0 | 0 | 0 | 00 | 00 | 00 |
| LW | 1 | 1 | 1 | 0 | 0 | 0 | 01 | 00 | 00 |
| SW | 0 | 1 | 0 | 1 | 0 | 0 | - | 01 | 00 |
| BEQ | 0 | 0 | 0 | 0 | 1 | 0 | - | 10 | 01 |
| JAL | 1 | - | 0 | 0 | 0 | 1 | 10 | 11 | - |

- **ResultSrc:** 00 = ALU result, 01 = data memory, 10 = PC + 4
- **ImmSel:** 00 = I, 01 = S, 10 = B, 11 = J
- **ALUOp:** 00 = add, 01 = subtract, 10 = decide from funct3 and funct7

## Example: how BEQ runs

`BEQ x3, x7, 8` at address 32, with x3 = 15 and x7 = 15:

1. The main control sees opcode `0x63` and sets `Branch = 1` and `ALUOp = 01`.
2. The ALU subtracts the two registers: 15 - 15 = 0, so `zero = 1`.
3. The program counter selects the branch target, because this condition is true:

~~~systemverilog
assign selector = (branch && zero) || jump;
~~~

4. On the next clock edge the PC becomes 32 + 8 = 40, so the instruction at address 36 is skipped.

If the registers were different, `zero` would be 0 and the PC would move to 36.

## Design decisions

- **BEQ reuses the ALU.** The comparison is a subtraction and a zero check, so no separate comparator is needed.
- **x0 is protected twice.** Writes to x0 are ignored, and reads of x0 always return zero.
- **Memories and registers read combinationally and write on the clock edge.** This is what lets LW finish in a single cycle.
- **LW sets the longest path:** PC, instruction memory, register read, ALU, data memory, then register write. A pipeline would split this path.
- **Two-level control.** The main control looks only at the opcode, and a small ALU control unit handles funct3 and funct7.

## Verification

| Testbench | What it checks |
|---|---|
| [`cpu_top_tb.sv`](CPU-RTL/TB/cpu_top_tb.sv) | Runs a full program on the CPU, then checks registers, data memory and PC |
| [`alu_control_tb.sv`](CPU-RTL/TB/alu_control_tb.sv) | ALU control decoding for ADD, SUB, OR, AND and BEQ |
| [`data_memory_tb.sv`](CPU-RTL/TB/data_memory_tb.sv) | Word write followed by read-back |

All three testbenches pass in QuestaSim.

### Top-level test program

| Address | Instruction | Expected result |
|---|---|---|
| 0 | `ADDI x1, x0, 10` | x1 = 10 |
| 4 | `ADDI x2, x0, 5` | x2 = 5 |
| 8 | `ADD x3, x1, x2` | x3 = 15 |
| 12 | `SUB x4, x1, x2` | x4 = 5 |
| 16 | `AND x5, x1, x2` | x5 = 0 |
| 20 | `OR x6, x1, x2` | x6 = 15 |
| 24 | `SW x3, 0(x0)` | memory[0] = 15 |
| 28 | `LW x7, 0(x0)` | x7 = 15 |
| 32 | `BEQ x3, x7, 8` | jumps to 40 |
| 36 | `ADDI x8, x0, 99` | must be skipped |
| 40 | `JAL x9, 8` | x9 = 44, jumps to 48 |
| 44 | `ADDI x10, x0, 77` | must be skipped |
| 48 | `ADDI x11, x0, 1` | x11 = 1 |
| 52 | `BEQ x0, x0, 0` | loops here, PC = 52 |

**Why x8 and x10 are checked:** the final PC alone does not prove that a jump worked. If BEQ or JAL fails to jump, the program still reaches address 52. The skipped instructions write marker values (99 and 77), so the test fails if a marker appears.

### Logisim tests

Before writing the RTL, I ran short programs on the Logisim schematic covering arithmetic, logic, memory, branch and jump instructions. For example, `ADDI x7, x0, 10`, `ADDI x9, x0, 20` and `ADD x2, x7, x9` gave x2 = 30.

## How to run

**QuestaSim**, from the repository root:

~~~bash
vlib work
vlog -sv CPU-RTL/RTL/*.sv CPU-RTL/TB/cpu_top_tb.sv
vsim -c cpu_top_tb -do "run -all; quit"
~~~

**Icarus Verilog** (free):

~~~bash
iverilog -g2012 -s cpu_top_tb -o cpu_tb CPU-RTL/RTL/*.sv CPU-RTL/TB/cpu_top_tb.sv
vvp cpu_tb
~~~

Icarus may print `sorry: constant selects` notices while compiling. They do not affect the result.

A passing run prints `CPU TEST COMPLETED` with no `FAIL` lines.

**Logisim:** open [`rv32i_single_cycle_cpu.circ`](rv32i_single_cycle_cpu.circ) in Logisim 2.7.1, select the `cpu` circuit, load a program into the Instruction Memory, reset, and toggle the clock.

## Limitations and next steps

- Supports 9 instructions, not the full RV32I set. Control decodes the opcode only, so other instructions that share an opcode, such as BNE, are not detected.
- Single-cycle, with no pipeline, cache, interrupts or exceptions.
- Next tests: BEQ with unequal registers, negative immediates, and non-zero memory offsets.
- Later: a randomized ALU testbench with a reference model, SystemVerilog Assertions, and functional coverage.

## Author

**Abed Alrahman Yosef**, Electrical Engineering student, Tel Aviv University

[LinkedIn](https://www.linkedin.com/in/abed-yosef-907527209)
