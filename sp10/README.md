# 3-to-8 Decoder using Verilog HDL

## 📌 Project Overview

A **3-to-8 Decoder** is a combinational digital circuit that converts a 3-bit binary input into one of eight output lines.

This project implements a **3-to-8 Decoder with Enable input** using Verilog HDL. The design is verified using a Verilog testbench and can be simulated using tools such as **Icarus Verilog**, **GTKWave**, **ModelSim**, or **Vivado**.

## 🎯 Objectives

* Design a 3-to-8 decoder using Verilog HDL.
* Understand the operation of combinational circuits.
* Implement an Enable input.
* Verify the design using a testbench.
* Observe the output using waveform simulation.

## 🔌 Inputs and Outputs

| Signal   | Direction | Description          |
| -------- | --------- | -------------------- |
| `A[2:0]` | Input     | 3-bit binary input   |
| `EN`     | Input     | Enable signal        |
| `Y[7:0]` | Output    | 8-bit decoded output |

## 📊 Truth Table

| EN | A2 | A1 | A0 | Y7 | Y6 | Y5 | Y4 | Y3 | Y2 | Y1 | Y0 |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 0  | X  | X  | X  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  |
| 1  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 1  |
| 1  | 0  | 0  | 1  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 1  |
| 1  | 0  | 1  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 1  | 0  |
| 1  | 0  | 1  | 1  | 0  | 0  | 0  | 0  | 0  | 1  | 0  | 0  |
| 1  | 1  | 0  | 0  | 0  | 0  | 0  | 1  | 0  | 0  | 0  | 0  |
| 1  | 1  | 0  | 1  | 0  | 0  | 1  | 0  | 0  | 0  | 0  | 0  |
| 1  | 1  | 1  | 0  | 0  | 1  | 0  | 0  | 0  | 0  | 0  | 0  |
| 1  | 1  | 1  | 1  | 1  | 0  | 0  | 0  | 0  | 0  | 0  | 0  |

> Note: For `A = 000`, the active output is `Y0`; for `A = 001`, it is `Y1`, and so on.

## 💻 Design Code

The decoder is implemented using a Verilog `case` statement inside an `always @(*)` block.

The Enable input controls the decoder:

* `EN = 1` → Decoder is enabled.
* `EN = 0` → All outputs are `0`.

## 🧪 Testbench

The testbench applies:

1. Enable disabled condition.
2. All eight possible 3-bit input combinations.
3. Enable disabled again.

The `$monitor` statement displays the input and output values during simulation.

## 📈 Expected Simulation

When `EN = 1`, only one output should be HIGH at a time.

Example:

```text
EN = 1, A = 000 → Y = 00000001
EN = 1, A = 001 → Y = 00000010
EN = 1, A = 010 → Y = 00000100
EN = 1, A = 011 → Y = 00001000
EN = 1, A = 100 → Y = 00010000
EN = 1, A = 101 → Y = 00100000
EN = 1, A = 110 → Y = 01000000
EN = 1, A = 111 → Y = 10000000
```

When `EN = 0`:

```text
Y = 00000000
```

## ▶️ Simulation using Icarus Verilog

Install Icarus Verilog and GTKWave.

Compile the design and testbench:

```bash
iverilog -o decoder_sim src/decoder_3to8.v testbench/decoder_3to8_tb.v
```

Run the simulation:

```bash
vvp decoder_sim
```

To generate a waveform, add `$dumpfile` and `$dumpvars` to the testbench:

```verilog
initial begin
    $dumpfile("decoder_3to8.vcd");
    $dumpvars(0, decoder_3to8_tb);
end
```

Then run:

```bash
iverilog -o decoder_sim src/decoder_3to8.v testbench/decoder_3to8_tb.v
vvp decoder_sim
gtkwave decoder_3to8.vcd
```

## 🛠️ Tools Used

* Verilog HDL
* Icarus Verilog
* GTKWave
* GitHub

## 📚 Applications

3-to-8 decoders are commonly used in:

* Memory address decoding
* Data routing
* Digital systems
* Control circuits
* Microprocessor systems
* Instruction decoding

## ✅ Conclusion

The 3-to-8 decoder was successfully designed and verified using Verilog HDL. The simulation confirms that for every 3-bit input combination, exactly one corresponding output is activated when the Enable signal is HIGH.

## 👩‍💻 Author

**Sake Pushpa**

B.Tech | Electronics and Communication Engineering
