# LDR-Based Light Fence Alarm

A light-beam "fence" alarm. A light-dependent resistor (LDR) watches a
light beam. When something blocks the beam, a 741 op-amp comparator
and a BC557 transistor trigger a 555 timer, which sounds a buzzer and
keeps it on for a while after the beam returns.

Built in the Electronic Devices Lab (2021) as a group project,
Revisited and improved in 2026.

## Background
This was my first analog circuit project. The circuit comes from a Circuit Digest reference design: https://circuitdigest.com/electronic-circuits/light-fence-circuit-diagram-with-alarm. When we built it in 2021 it did not work at first. After a lot of troubleshooting it suddenly worked, but I never fully understood why, and the simulation never behaved properly either. Our instructor explained the whole circuit to me, and I remembered the project well.

Five years later, I went back to it, spent over 5 hours working
through each stage, and got the circuit working properly in a Proteus
simulation. I understand the logic now, and I made two changes that
make the design more robust and closer to the 741 datasheet limits.

## How the Circuit Works

**1. Light sensing.** The LDR and a potentiometer form a voltage
divider that feeds pin 2 (inverting input) of the 741. The
potentiometer sets the sensitivity. When light hits the LDR its
resistance is very low and pin 2 is pulled close to ground. When the
beam is blocked, the LDR resistance rises and pin 2 goes up.

**2. Comparator (741).** The 741 runs from a single 9 V battery and
compares pin 2 with a fixed reference on pin 3. Because of how the 741
is built, its output swings only between about 1.5 V and 7 V, not the
ideal 0 V to 9 V.

**3. Transistor stage (BC557).** The 741 output drives a BC557 PNP
transistor through a 1 kΩ resistor. When the beam is blocked the output
goes low and the transistor turns on, pulling the 555's trigger node
down.

**4. Alarm timer (555).** The 555's internal divider (three 5 kΩ
resistors) splits the 9 V supply into 3 V and 6 V reference levels:
- **Triggering the alarm (pin 2, TR below 3 V):** when light is blocked,
  the BC557 pulls the 10 µF capacitor down to about 2.4 V, below 3 V.
  That trips pin 2 and drives pin 3 (output) to +9 V, so the buzzer
  turns on.
- **Resetting the alarm (pin 6, TH above 6 V):** when light returns and
  the BC557 turns off, the 1 MΩ and 100 kΩ resistors slowly charge the
  10 µF capacitor above 6 V. That trips pin 6 and sets pin 3 back to
  0 V, so the buzzer turns off.
- **Hold-on delay:** the 1 MΩ + 100 kΩ + 10 µF combination has a large
  RC time constant (about 11 s), so the alarm stays on for a noticeable
  time even after a brief interruption of the beam.
- **Noise decoupling:** a 0.1 µF capacitor on pin 5 (CV) filters
  high-frequency noise from the supply, keeping the 6 V threshold
  steady and avoiding false triggers.

| Condition | Pin 2 | 741 output | BC557 | Buzzer |
|-----------|-------|------------|-------|--------|
| Beam intact (light on LDR) | close to 0 V | high | off | off |
| Beam blocked | about 6.7 V (simulated) | about 1.5 V | on | on |

## Improvements I Made
The 741 datasheet says its input pins must stay about 2 to 3 V below
the supply voltage, which is 9 V here, so a good level for pin 3 is
6 to 7 V. Feeding about 9 V to the inputs can saturate the 741's input
stage and risks output phase reversal. I made two small changes:

1. **Voltage divider at pin 3.** I added a 10 kΩ resistor to ground to
   form a divider with the 5.6 kΩ resistor, which gives a stable
   reference of about 5.77 V at pin 3, well within the allowed range.
2. **15 kΩ resistor in parallel with the LDR.** This keeps the voltage
   at pin 2 below 7 V when the beam is blocked (about 6.72 V in the
   simulation), so it also stays within the 741's input range.

With these changes, light on the LDR gives about 5.77 V (pin 3) against
nearly 0 V (pin 2), so the output goes high. With the beam blocked,
pin 2 (about 6.72 V) is above pin 3, so the output goes low (about
1.5 V).

## PCB Layout
After fixing and understanding the circuit, I designed a PCB layout for
the modified version in KiCad 7.0.

<img width="1165" height="558" alt="PCB" src="https://github.com/user-attachments/assets/2b1765d6-2da6-46aa-811d-227892f61138" />


- Design tool: KiCad 7.0
- Based on: the modified circuit with the 10 kΩ divider resistor and
  the 15 kΩ resistor across the LDR
- Board size: 74.1 mm x 24.8 mm
- Layers: 1 (bottom copper only)
- Status: designed only (not fabricated)

## Circuit Diagrams
**Reference circuit (Circuit Digest)**
<p align="center">
<img width="80%" alt="ED project circuit Diagram" src="https://github.com/user-attachments/assets/b2b55a97-120a-4fae-b505-f745a45a477c" /></p>


**My modified circuit (Proteus simulation)**
<img width="929" height="496" alt="Circuit Diagram" src="https://github.com/user-attachments/assets/4c95fe68-3d87-4da1-bdbe-8407ef89ef24" />


Note: the component numbers (R1, R2, ...) differ between the two
diagrams, so this README describes components by value.

## Tools
- Proteus (simulation file included in this repo)
- KiCad 7.0 (PCB layout)

## Repository Contents
- `LDR-Light-Fence.pdsprj` - Proteus simulation of the modified circuit
- `LDR-Light-Fence.kicad_pro`, `LDR-Light-Fence.kicad_sch`, `LDR-Light-Fence.kicad_pcb` - KiCad 7.0 project (schematic and PCB layout)
- `LDR-Light-Fence.pdf` - plot of the PCB layout

## Acknowledgements
Thank you to Mr. Mushtaq, who taught us electronics and sparked my
interest in learning it. His explanation of this circuit is why I could
come back to it years later.

## Authors
Zain Rizwan - Electrical Engineer<br>
Electronic Devices Lab group project (2021), with Emaan
