# SAP-1 (Simple-As-Possible) 8-Bit CPU Architecture 💻⚡

## 📌 Project Overview
This repository contains a full functional simulation of the **SAP-1 (Simple-As-Possible 1) Computer Architecture** designed and verified using **Logisim**. This project demonstrates the fundamental concepts of computer organization, machine-level execution cycles (Fetch-Decode-Execute), hardware gating, and microprogram control routing.

The architecture handles basic operational instructions, demonstrating how data flows across an 8-bit bus between specialized hardware registers, memory units, and an Arithmetic Logic Unit (ALU).

Developed as part of the **Computer Architecture and Design** course at the University of Science and Technology in zewailcity.

---

## 🏗️ Hardware Architecture & System Components
The CPU is modularly designed around a central 8-bit common bus architecture and consists of the following custom-built sub-circuits:

1. **Program Counter (PC)**: A 4-bit synchronous counter that tracks and outputs the memory address of the next instruction to be fetched.
2. **Memory Address Register (MAR)**: Holds the current 4-bit address for the RAM during the memory-read operations.
3. **16x8 RAM (Memory Cell)**: The main memory storage holding up to 16 bytes of combined instructions and program data.
4. **Instruction Register (IR)**: Splitting the fetched 8-bit byte into a 4-bit Opcode (fed to the Control Unit) and a 4-bit Operand address.
5. **Accumulator (Register A) & Register B**: 8-bit storage registers used to feed raw data into the ALU and hold computational outputs.
6. **Arithmetic Logic Unit (ALU)**: Performs 8-bit dynamic binary addition and subtraction configurations based on the control word signals.
7. **Control Unit (Matrix Decoder)**: The "brain" of the CPU; decodes raw opcodes into specific control state lines ($C_0, C_1, C_2...$) to orchestrate hardware data enabling ($OE$) and write-enables ($WE$) smoothly across the system clock cycles.

---

## ⚙️ Instruction Set Architecture (ISA) Supported
The microprogram control matrix is mapped out to execute standard SAP-1 instructions natively:
* **LDA (Load Accumulator)**: Fetches data from RAM and loads it directly into Register A.
* **ADD**: Signals the ALU to add the contents of Register B to Accumulator A.
* **SUB**: Signals the ALU to subtract Register B from Accumulator A.
* **OUT**: Routes the Accumulator's data to the binary output display register.
* **HLT (Halt)**: Stops the system clock and terminates program execution loop.

---
