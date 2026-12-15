Day 2 – Application Binary Interface (ABI) and Basic Verification Flow

1. Overview

Day 2 focused on the Application Binary Interface (ABI) and the basic concepts of hardware verification. The session introduced how functions communicate through processor registers and how hardware designs can be tested using simulation.

2. Topics Covered

- Introduction to Application Binary Interface (ABI).
- RISC-V register conventions.
- Function calling conventions.
- Function arguments and return values.
- Stack pointer and stack management.
- RISC-V assembly instructions.
- Introduction to hardware verification.
- Verilog simulation using Icarus Verilog.
- Testbench fundamentals.
- Waveform observation and analysis.

3. Technical Understanding

ABI defines the conventions that allow software components to communicate with each other. It specifies register usage, function arguments, return values, and stack management.

In RISC-V, registers such as "a0–a7", "ra", and "sp" play important roles in function execution.

Hardware verification checks whether a digital design behaves as expected. A Verilog testbench applies input signals to a design and checks its outputs through simulation.

Icarus Verilog is used for compiling and running Verilog simulations, while GTKWave can be used to observe generated waveforms.

4. Practical Work

The session introduced ABI-related programming concepts and the basic hardware simulation flow.

Relevant programs, testbenches, simulation results, and waveform screenshots will be maintained in the respective repository folders.

5. Learning Outcome

Understood the purpose of ABI, RISC-V function calling conventions, stack management, and the basic process of verifying hardware designs through simulation.

