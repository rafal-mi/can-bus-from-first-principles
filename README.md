# CAN Bus from First Principles

From electrodynamics through analog and digital electronics to automotive software.

Why does the CAN bus need two 120 Ω resistors? Why must they be at the ends of the cable? This textbook starts with these questions rather than with the format of a CAN message.

We will study classical high-speed CAN first, and extend the discussion to CAN FD later.

## Contents

### Part I — Electrodynamics and the transmission line

1. [The physical anatomy of a CAN bus](chapters/01-physical-anatomy.md)
2. From Maxwell's equations to circuit theory
3. Electric and magnetic fields of two conductors
4. Distributed circuit parameters and the telegrapher's equations
5. Propagation of electromagnetic waves along a cable
6. Characteristic impedance
7. Reflection, termination and electromagnetic energy
8. Twisted pair, differential and common-mode signals, and interference

### Part II — Analog and digital electronics

9. The CAN transmitter: transistor circuits
10. The CAN receiver: differential amplification, thresholds and hysteresis
11. Dominant and recessive states and distributed Boolean logic
12. Bit timing, synchronization and sampling

### Part III — Communication protocol

13. Arbitration
14. CAN frames and bit stuffing
15. CRC over the field of two elements
16. Error detection, fault confinement and bus-off

### Part IV — Implementation and automotive systems

17. A microcontroller's CAN peripheral
18. Embedded Rust on STM32: registers, interrupts and hardware debugging
19. Linux SocketCAN: virtual and physical interfaces
20. ECU communication, ISO-TP, OBD-II and UDS
21. Beyond Classical CAN: CAN FD

Only linked chapters have been drafted. The remaining titles are a working plan.

## Laboratory milestones

| Milestone | Outcome | Tools |
|---|---|---|
| M0 | Explain the ideal wire approximation, derive the transmission-line equations and compare termination configurations | Multimeter, KiCad/ngspice |
| M1 | Explain and simulate the transmitter and receiver, then examine real bus waveforms | KiCad/ngspice, oscilloscope, CAN transceivers |
| M2 | Exchange frames on an isolated two-node bench bus and inspect CAN peripheral registers | STM32F3DISCOVERY, second CAN node, Rust, GDB |
| M3 | Connect the bench network to Linux and our simulated ECU | USB-CAN interface, SocketCAN, Rust |

For each experiment we distinguish predictions, simulation results and physical measurements. Measurements are not reported until performed. Firmware exercises include source-level and register-level debugging.

## References

- Hermann A. Haus and James R. Melcher, [Electromagnetic Fields and Energy](https://ocw.mit.edu/courses/res-6-001-electromagnetic-fields-and-energy-spring-2008/), MIT OpenCourseWare.
- David J. Griffiths, *Introduction to Electrodynamics*.
- David M. Pozar, *Microwave Engineering*.
- Adel S. Sedra et al., *Microelectronic Circuits*.
- Texas Instruments, [Controller Area Network Physical Layer Requirements, SLLA270](https://www.ti.com/lit/an/slla270/slla270.pdf).
- Analog Devices, [AN-1123: Controller Area Network Implementation Guide](https://www.analog.com/en/resources/app-notes/an-1123.html).
- ISO 11898-1 and ISO 11898-2 (normative specifications).

## Related projects

- [Automotive ECU in Rust](https://github.com/rafal-mi/automotive-ecu-rust)
- [ELM327 simulator in Rust](https://github.com/rafal-mi/elm327-rust)
- [OBD Lab for Android](https://github.com/rafal-mi/obd-lab)

The textbook is written in Markdown with LaTeX mathematics; schematics, simulations and firmware will be added alongside the relevant chapters.
