# Electronics Redesign Requirements
## General Requirements
1. All SMD Components should be on one side of PCB to facilitate ordering PCBs pre-fabbed.
1. Utilize JLCPCB SMD components wherever possible to facilitate fabrication.
1. Utilize LCSC through-hole (PTH) components as they ship with JLCPCB. 
1. Power and bus connectors should be placed on opposing sides of PCB to allow under-console “flow” of cables horizontally without additional stresses, with the option of utilizing.
1. Remove bus terminator resistor positions from PCBs. Operators can simply replace the connector at the end of the bus with the resistor.
1. Remove 12V transistors from PCBs. Can specify a COTS replacement.
1. Utilize common PCB components as specified in Table 1 wherever possible.
1. Utilize existing PCB footprints for unique PCBs wherever possible to minimize mechanical redesign.
1. Evaluate if different PCB for mega masters is desirable.
1. Utilize tactile switches instead of dome switches throughout pit.
1. Utilize Arduino and DCS-BIOS control stack.
1. Utilize test points as required on PCB.
1. Input electrical requirement: 120AC @ 60hz.
### Inputs
1. Utilize 10k pulldown resistors on all digital inputs.
### Common Connectors/Buses
1. ABSIS Standard Data Bus
   - RS485 (via MAX487)
   - Usage: A, B, GND (3 wire) - What gauge wire?
   - Straight Male Connector: TBD
   - RA Male Connector: TBD
   - Female Connector (Cable Side): TBD
1. ABSIS Standard Power Bus
   - Usage: 3.3V, 5V, 12V, GND - What gauge wire?
   - Straight Male Connector: TBD
   - RA Male Connector: TBD
   - Female Connector (Cable Side): TBD
### PCB Design Rules
1. Comply with [JLCPCB design rules](https://jlcpcb.com/capabilities/Capabilities)
1. All PCBs shall be 2 layer max, except UFC which may be 4-6 layer max.
#### Bypass Caps
1. When in doubt, give each IC power pin a 0.1 µF ceramic cap, preferably size 0805 or smaller, in parallel with a 10 µF polarized tantalum or ceramic. You can probably omit the 10 µF cap, or replace it with something smaller, if you are concerned only about high-frequency noise.
1. If you need to compensate for long-term supply deviations that will require large amounts of stored charge, you may need to give each IC an additional larger capacitor, say 47 µF.
1. Locate the high-frequency ceramic caps as close to the power pin as possible, and use short traces and vias to minimize parasitic inductance and resistance. (within .3" of power pin.) The location of larger capacitors intended for low-frequency bypassing is not quite as critical, but these also should be close to the IC—within a half-inch or so.
## Arduino Based Simulator Interface System (ABSIS) Requirements
### ABSIS Nano
### ABSIS Mega
### ABSIS Bus Master(?)
### 12V Output Drivers
## UIP PCBs:
### .55 SQ Indicator PCB
### Master Mode Pushbutton PCB
### UFCv4
### DDI/AMPCD Controller PCB
### DDI Button PCB
### AP Module PCB
### Right Eyebrow Warning Indicator PCB
### Left Eyebrow Warning Indicator PCB
## LIP PCBs:
### AMPCD Button PCB
### IFEI Button PCB
### JETT Select PCB
### RWR Control Panel PCB
## Right Console PCBs:
### Caution Panel PCB
## Left Console PCBs:
### Throttle PCB(s?)
## Center Tub PCBs:
### Stick PCB(s?)