# 1. The physical anatomy of a CAN bus

## 1.1. The circuit

Before studying messages or bits, consider a simple high-speed CAN bus (ISO 11898-2). Its two signal conductors are called CAN_H and CAN_L.

```text
                  High-speed CAN trunk
 CAN_H    o─────────────o─────────────o
          │             │             │
          │             │             │
        [120 Ω]     Transceiver    [120 Ω]
          │             │             │
          │             │             │
 CAN_L    o─────────────o─────────────o
```

The transceiver symbol represents only its two bus terminals; its power, ground and digital connections are omitted. Additional nodes can connect through short branches. The resistors join CAN_H to CAN_L at the two physical ends of the trunk.

Why does this circuit contain two resistors, each of 120 Ω?

## 1.2. The static circuit model

Assume ideal conductors and neglect the input conductance of the transceivers. In a static circuit, both resistors are connected between the same two nodes. They are in parallel.

Let $V_H$ and $V_L$ be the electric potentials of the two nodes with respect to the same reference. Define their voltage difference by

$$
V_d = V_H - V_L.
$$

By Ohm's law, the sum of the two resistor currents (positive from H to L) is

$$
I = \frac{V_d}{120\ \Omega} + \frac{V_d}{120\ \Omega}
  = \frac{V_d}{60\ \Omega}.
$$

Thus the equivalent resistance in this model is $60\ \Omega$.

If the differential voltage is 2 V, the two resistors together draw approximately 33.3 mA. Each dissipates approximately 33.3 mW. These are illustrative steady-state values, not transceiver specifications.

## 1.3. Experiment 1 — Resistance between CAN_H and CAN_L

**Equipment:** multimeter, two nominal 120 Ω resistors, two lengths of wire.

Use an isolated, unpowered bench circuit with no transceivers or vehicle attached.

1. Measure the resistors individually and record their actual values.
2. Connect one resistor across the wires at the left end. Measure resistance across the wires at the midpoint.
3. Add the second resistor at the right end. Repeat the measurement.
4. Remove both resistors and place a single nominal 60 Ω resistor across the wires at the midpoint instead. Repeat. If a 60 Ω resistor is unavailable, connect the two 120 Ω resistors in parallel at the midpoint.

| Configuration | Ideal predicted resistance | Measured resistance |
|---|---:|---:|
| One termination | 120 Ω | |
| Two end terminations | 60 Ω | |
| Equivalent midpoint termination | 60 Ω | |

The two last configurations are equivalent for this ideal DC measurement. Actual readings depend on resistor tolerance, wire and contact resistance, and meter accuracy.

The multimeter does not establish that the configurations are equivalent for time-dependent signals.

## 1.4. Where the static model fails

A voltage disturbance requires a finite time to travel along the cable. Suppose, purely as an example, that its propagation speed is $v=2\times10^8\ \mathrm{m/s}$. For a distance of $\ell=40\ \mathrm{m}$,

$$
t_p=\frac{\ell}{v}=200\ \mathrm{ns}.
$$

The round-trip delay is 400 ns. At a bit rate of 1 Mbit/s, the bit duration is 1 μs. The delay must also be compared with the electrical rise and fall times, which can be much shorter than a bit.

In this regime, it is not sufficient to describe the two conductors as two equipotential circuit nodes. We need a spatially distributed electromagnetic model.

The 120 Ω value is chosen to match the nominal differential characteristic impedance of the cable. Characteristic impedance is not its DC resistance. We will derive its meaning, and the need for termination at both ends, after establishing the relevant electrodynamics.

**Next:** When is the concept of an ideal wire justified? What does voltage mean in a time-dependent electromagnetic field?

## References

- Texas Instruments, [Controller Area Network Physical Layer Requirements, SLLA270](https://www.ti.com/lit/an/slla270/slla270.pdf), especially the physical-layer and termination sections.
- Analog Devices, [AN-1123: Controller Area Network (CAN) Implementation Guide](https://www.analog.com/en/resources/app-notes/an-1123.html).
