Nand2Tetris: Building a Modern Computer from First Principles
This repository contains my complete, ground-up implementation of the Nand2Tetris architecture. The overarching goal of this project was to build a functional computer system and a high-level programming language entirely from scratch. This project demystifies the "magic" of computing by bridging the massive gap between a single hardware chip and high-level object-oriented software.

Phase 1: Hardware Construction (Folders 1–5)


Starting with nothing but a single, primitive NAND gate, I utilized a Hardware Description Language (HDL) and a hardware simulator to construct the physical architecture step-by-step:

Elementary Logic: Built foundational logic gates (AND, OR, NOT) and routing chips (Multiplexers, Demultiplexers).

Processing: Designed a fully functional Arithmetic Logic Unit (ALU) to compute arithmetic and logical operations.

Memory Architecture: Developed sequential logic components, including Registers, RAM, and ROM.

The Hack Computer: Integrated the CPU, Memory, and memory-mapped I/O (Screen and Keyboard) into a completely functional, general-purpose computer system.


Phase 2: The Software & Compilation Hierarchy (Folders 6–10)



With the hardware established, I built the translation layers required to make the computer programmable:

The Assembler: Developed a translator that converts Hack assembly language directly into the binary machine code (1s and 0s) that the custom hardware can execute.

The Virtual Machine (The Middle Layer): Implemented a stack-based VM architecture capable of handling core programming constructs like functions, loops, and conditional (if) statements. I built a VM Translator that converts this intermediate VM code down into Hack assembly.

The Jack Compiler: Jack is a custom, object-oriented, Java-like high-level programming language. I built a full compiler pipeline (handling tokenizing, parsing, and code generation) to translate Jack code into the intermediate VM language.


Phase 3: The Application Layer (Folder 9)



To fully grasp the mechanics of the Jack language before building its compiler, I wrote a complete, interactive game directly in Jack. This served as the ultimate system test: the high-level game code compiles into VM code, which is translated into assembly, converted into binary, and finally executed by the custom CPU to render graphics on the simulated screen.
