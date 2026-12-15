Day 5 – Pipelining and Completing the RISC-V CPU

1. Overview

Day 5 focused on pipelining a RISC-V processor and extending the basic CPU implementation. The session introduced pipeline stages, instruction flow, validity signals, and hazards using TL-Verilog and the Makerchip platform.

2. Topics Covered

- Introduction to pipelined RISC-V architecture.
- Pipelining and its importance.
- Waterfall logic diagram.
- Instruction flow across pipeline stages.
- Program Counter (PC) alignment.
- Instruction fetch and decode.
- Register read and write stages.
- ALU execution stage.
- Register write-back stage.
- RISC-V instruction hazards.
- Dependency between instructions.
- Validity ("$valid") signal.
- Three-cycle RISC-V implementation.
- Branch handling in a pipeline.
- Completing the RISC-V CPU implementation.

3. Technical Understanding

Pipelining: Pipelining divides processor operations into multiple stages so that different instructions can be processed simultaneously at different stages.

Pipeline Stages: The processor operation is organized into stages such as instruction fetch, decode, register read, execution, and register write-back.

Waterfall Logic Diagram: This diagram helps visualize how instructions move through different pipeline stages over successive clock cycles.

Instruction Hazards: Hazards occur when instruction execution creates dependencies or conflicts that affect the correct flow of instructions.

Validity Signal: The "$valid" signal identifies whether an instruction in a pipeline stage is valid and should be processed.

Branch Handling: Branch logic controls the next program counter value when a branch instruction is taken.

4. Practical Implementation

The workshop covered the following implementation activities:

- Developing a pipelined RISC-V processor.
- Studying pipeline timing using waterfall diagrams.
- Understanding instruction dependencies and hazards.
- Implementing a three-cycle validity mechanism.
- Aligning signals across pipeline stages.
- Handling branch instructions and valid branch signals.
- Debugging and testing the pipelined CPU.

5. Learning Outcomes

Understood the basic working of a pipelined RISC-V processor, instruction flow across pipeline stages, the role of validity signals, and the challenges associated with instruction dependencies and branch handling.

