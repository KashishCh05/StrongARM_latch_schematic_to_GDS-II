# StrongARM_latch_schematic_to_GDS-II
This project focuses on the transistor-level design and full-custom physical implementation of a StrongARM Dynamic Comparator using Cadence Virtuoso in 180nm CMOS technology.

<img width="268" height="216" alt="image" src="https://github.com/user-attachments/assets/39874dbd-21b3-46b1-8ce6-5fb346e9e4c4" />


## 1. Project Overview


The StrongARM comparator is a clocked regenerative comparator widely used in high-speed, low-power analog and mixed-signal integrated circuits, particularly in Analog-to-Digital Converters (ADCs).

The design process covers the complete custom IC implementation flow, starting from transistor-level schematic design and simulation, followed by layout development, physical verification, parasitic extraction, and final GDS-II generation.

 <img width="360" height="504" alt="image" src="https://github.com/user-attachments/assets/7aa5d287-93a4-42a5-aef4-4cf379547632" />

 
## 2. Project Objectives

- Design a StrongARM dynamic latch comparator at transistor level.
- Understand regenerative latching and dynamic comparator operation.
- Verify comparator functionality through transient simulation.
- Develop a full-custom layout.
- Perform Design Rule Check (DRC) and Layout Versus Schematic (LVS).
- Perform parasitic resistance and capacitance extraction.
- Generate the final GDS-II layout file.

## 3. Circuit Architecture

The StrongARM dynamic comparator consists of:

- **Input Differential Pair:** Compares the input voltages.
- **Clock-Controlled Transistors:** Control the precharge and evaluation phases.
- **Regenerative Latch:** Amplifies the small differential input through positive feedback.
- **Output Stage:** Provides complementary digital outputs (OUT+ and OUT−).

## 4. Operating Principle

The comparator operates in two main phases:

### Reset / Precharge Phase
- When the clock is LOW, the comparator resets.
- The internal output nodes are precharged.
- The regenerative latch is inactive.

### Evaluation Phase
- When the clock is HIGH, the comparator evaluates the differential input.
- A small voltage difference between the input terminals is amplified.
- Positive feedback regenerates the voltage difference.
- The outputs settle to complementary logic levels.

## 5. Design Specifications

| Parameter | Value |
|---|---|
| Circuit | StrongARM Dynamic Comparator |
| Technology | 180nm CMOS |
| Supply Voltage | 1.8 V |
| Design Type | Transistor-level full-custom design |
| EDA Tool | Cadence Virtuoso |
| Output | OUT+ and OUT− |
| Final Layout Format | GDS-II |

## 6. Design and Implementation Flow

1. Transistor-level schematic design.
2. DC operating point and transient simulation.
3. Functional verification of comparator outputs.
4. Full-custom layout implementation.
5. Design Rule Check (DRC).
6. Layout Versus Schematic (LVS).
7. Parasitic RC extraction.
8. Post-layout simulation.
9. Final GDS-II generation.

## 7. Tools and Technologies

- Cadence Virtuoso Schematic Editor
- Cadence Spectre Simulator
- Cadence Layout Editor
- 180nm CMOS PDK
- DRC and LVS verification
- Parasitic RC Extraction
- GDS-II Layout Generation


## 8. Key Learning Outcomes

- Understanding dynamic comparator operation.
- Transistor-level CMOS circuit design.
- Regenerative feedback and latch operation.
- Full-custom IC layout development.
- Physical verification using DRC and LVS.
- Parasitic extraction and post-layout analysis.
- Complete schematic-to-GDS-II design flow.

## 9. Conclusion

The project demonstrates the complete full-custom implementation of a StrongARM dynamic comparator using Cadence Virtuoso in 180nm CMOS technology. The design progresses from transistor-level schematic development to layout verification, RC extraction, and final GDS-II generation.

This work provides practical experience in analog and mixed-signal IC design and the physical implementation flow.
