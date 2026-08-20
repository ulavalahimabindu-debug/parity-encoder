# Priority Encoder (Verilog)

## Overview

This project implements an **8-to-3 Priority Encoder** in Verilog HDL.

A priority encoder outputs the binary code of the highest-priority active input. If multiple inputs are active simultaneously, only the highest-priority input is encoded.

---

## Features

- 8-to-3 Priority Encoder
- Valid output signal
- Verilog HDL implementation
- Complete testbench
- Simulation ready
- Easy to synthesize

---

## Truth Table

| Input | Output |
|--------|--------|
|10000000|111|
|01000000|110|
|00100000|101|
|00010000|100|
|00001000|011|
|00000100|010|
|00000010|001|
|00000001|000|

---

## Project Structure

```
Priority-Encoder/
│── src/
│── testbench/
│── simulation/
│── README.md
```

---

## Simulation

Compile

```bash
iverilog -o priority_encoder src/priority_encoder.v testbench/priority_encoder_tb.v
```

Run

```bash
vvp priority_encoder
```

Generate Waveform

```bash
gtkwave priority_encoder.vcd
```

---

## Tools Used

- Verilog HDL
- Icarus Verilog
- GTKWave

---

## Applications

- Interrupt Controllers
- CPU Design
- Bus Arbitration
- Digital Communication
- Embedded Systems

---

## Author

Your Name
