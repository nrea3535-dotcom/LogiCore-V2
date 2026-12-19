# LogiCore V2 · Digital logic trainer

I designed this two-layer PCB in KiCad to show how six logic gates respond to the same pair of switches. Flip A or B and you can compare the outputs side by side, without a microcontroller or firmware. I had the board manufactured and assembled, then tested the working hardware.

[View the schematic (PDF)](docs/schematic.pdf) · [PCB layout](docs/layout.png) · [Test guide](#test-guide)

![Assembled LogiCore V2 board with USB-C power, two switches and six logic outputs](docs/assembled.webp)

## Try it

Set A and B high. OR and XOR agree when only one input is high, but now OR stays on and XOR turns off. Flip B back and forth while watching NOT. Its output stays the same because only A drives the inverter.

## Circuit design

- **Inputs** — SW1 and SW2 select 5 V or ground. Each input has a 10 kΩ pull-down and its own indicator LED.
- **Logic** — Six 74HC ICs each supply one active gate. Unused gate inputs are tied to ground so they don't float.
- **Outputs** — Each gate drives an LED through a 2.2 kΩ resistor. A test point before the resistor gives direct access to the logic signal.
- **Power** — The 5 V USB-C input uses two 5.1 kΩ CC resistors and a 200 mA fuse. A 4.7 µF capacitor sits on the supply rail, with 100 nF of local decoupling per IC.

[![Schematic showing the gate circuits, input switches and USB-C power supply](docs/schematic.png)](docs/schematic.pdf)

## PCB layout

![KiCad render of the unpopulated board with two input switches on the left, six IC footprints in the center and LED positions on the right](docs/board.png)

*KiCad render of the bare PCB, 146 × 102.5 mm.*

The rows follow the signal path from left to right. Each gate's IC, resistor, LED and output test point share a row. Red traces are on the front copper layer and blue traces are on the back.

![Front and back routing with silkscreen and board outline](docs/layout.png)

## Test guide

D7 and D8 indicate A and B. Cycle through the four switch combinations and compare the six output LEDs with the expected values below. **1** means lit and **0** means off.

| A | B | AND | NAND | OR | NOT A | NOR | XOR |
|:-:|:-:|:---:|:----:|:--:|:-----:|:---:|:---:|
| 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0 |

For a meter check, use TP10 as ground. TP9 is the 5 V rail, and TP7 and TP8 are inputs A and B.

| Gate | IC | LED | Output |
|---|---|---|---|
| AND | U1 · 74HC08 | D1 | TP1 |
| NAND | U2 · 74HC00 | D2 | TP2 |
| OR | U3 · 74HC32 | D3 | TP3 |
| NOT A | U4 · 74HC04 | D4 | TP4 |
| NOR | U5 · 74HC02 | D5 | TP5 |
| XOR | U6 · 74HC86 | D6 | TP6 |

## KiCad 10 source files

- [Schematic](LogicCore%20V2.kicad_sch)
- [PCB design](LogicCore%20V2.kicad_pcb)
