![RV32I CPU](./banner.png)

# RV32I Single-Cycle CPU in SystemVerilog

A 32-bit single-cycle RISC-V CPU that runs 9 RV32I instructions. I first built the datapath as a schematic in Logisim, then wrote it as SystemVerilog RTL and tested it with self-checking testbenches.

- **Design:** 10 SystemVerilog modules, integrated in one top-level CPU
- **Verification:** 3 self-checking testbenches, including a top-level test that runs a RISC-V program
- **Tools:** SystemVerilog, QuestaSim, Intel Quartus Prime, Logisim

## Datapath

![CPU datapath in Logisim](./datapath.png)

Every instruction completes in one clock cycle. The next PC is `PC + 4`, or `PC + immediate` for `JAL` and for `BEQ` when the two registers are equal.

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

## RTL modules

| File | Role |
|---|---|
| [`cpu_top.sv`](CPU-RTL/RTL/cpu_top.sv) | Top level: connects the datapath and control |
| [`program_counter.sv`](CPU-RTL/RTL/program_counter.sv) | Holds the PC and selects the next address |
| [`instruction_memory.sv`](CPU-RTL/RTL/instruction_memory.sv) | 256-word instruction memory |
| [`instruction_splitter.sv`](CPU-RTL/RTL/instruction_splitter.sv) | Splits the instruction into its fields |
| [`main_control.sv`](CPU-RTL/RTL/main_control.sv) | Generates control signals from the opcode |
| [`alu_control.sv`](CPU-RTL/RTL/alu_control.sv) | Selects the ALU operation |
| [`immediate_generator.sv`](CPU-RTL/RTL/immediate_generator.sv) | Builds sign-extended I, S, B and J immediates |
| [`registerfile.sv`](CPU-RTL/RTL/registerfile.sv) | 32 registers, two read ports, one write port, x0 fixed at zero |
| [`ALU.sv`](CPU-RTL/RTL/ALU.sv) | ADD, SUB, AND, OR |
| [`data_memory.sv`](CPU-RTL/RTL/data_memory.sv) | 256-word data memory |

## Verification

| Testbench | What it checks |
|---|---|
| [`cpu_top_tb.sv`](CPU-RTL/TB/cpu_top_tb.sv) | Runs a program that uses all 9 instructions, then checks registers, data memory and PC. Also checks that the instructions after a taken BEQ and JAL are skipped |
| [`alu_control_tb.sv`](CPU-RTL/TB/alu_control_tb.sv) | ALU control decoding for ADD, SUB, OR, AND and BEQ |
| [`data_memory_tb.sv`](CPU-RTL/TB/data_memory_tb.sv) | Word write followed by read-back |

All three testbenches pass in QuestaSim.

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

##
