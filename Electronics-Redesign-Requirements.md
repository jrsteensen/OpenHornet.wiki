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
1. Utilize 10k pullup resistors on all digital inputs.
### Cockpit Backlighting System
1. Utilize ABSIS Backlighting Bus.

### Common Connectors/Buses
1. ABSIS Power-In Bus
   - Type: PWR
   - Usage: 12v, 5v, 3.3v, GND (6 wire, 20 AWG)
   - Straight Header: [0430450412](https://www.molex.com/molex/products/part-detail/pcb_headers/0430450412)
   - Right-Angle Header: [0430450400](https://www.molex.com/molex/products/part-detail/pcb_headers/0430450400)
   - Cable Assy: [0451320401 (150mm)](https://www.molex.com/molex/products/part-detail/cable_assemblies/0451320401), [0451350403 (300mm)](https://www.molex.com/molex/products/part-detail/cable_assemblies/0451320403), [0451350410 (1m)](https://www.molex.com/molex/products/part-detail/cable_assemblies/0451320410)
   - Notes: This is used for Mega Master & Backlighting Controller
1. ABSIS Bus
   - Type: RS485 (via MAX487) + PWR
   - Usage: 12v, 5v, 3.3v, RS485-A, RS485-B, GND (6 wire, 20 AWG)
   - Straight Header: [0430450612](https://www.molex.com/molex/products/part-detail/pcb_headers/0430450612)
   - Right-Angle Header: [0430450621](https://www.molex.com/molex/products/part-detail/pcb_headers/0430450621)
   - Cable Assy: [0451320601 (150mm)](https://www.molex.com/molex/products/part-detail/cable_assemblies/0451320601), [0451320603 (300mm)](https://www.molex.com/molex/products/part-detail/cable_assemblies/0451320603), [0451320610 (1m)](https://www.molex.com/molex/products/part-detail/cable_assemblies/0451320610)
1. ABSIS Backlighting Bus
   - Usage: PWM, 5V, GND (3 wire, 20 AWG)
   - Straight Header: [436500315](https://www.molex.com/molex/products/part-detail/pcb_headers/436500315)
   - Right-Angle Header: [436500300](https://www.molex.com/molex/products/part-detail/pcb_headers/436500300)
   - Cable Assy: [1451320300 (75mm)](https://www.molex.com/molex/products/part-detail/cable_assemblies/1451320300), [1451320301 (150mm)](https://www.molex.com/molex/products/part-detail/cable_assemblies/1451320301), [1451320303 (300mm)](https://www.molex.com/molex/products/part-detail/cable_assemblies/1451320303), [1451320310 (1m)](https://www.molex.com/molex/products/part-detail/cable_assemblies/1451320310)
### PCB Design Rules
1. Comply with [JLCPCB design rules](https://jlcpcb.com/capabilities/Capabilities)
1. All PCBs shall be 2 layer max, except UFC which may be 4-6 layer max.
#### Bypass Caps
1. When in doubt, give each IC power pin a 0.1 µF ceramic cap, preferably size 0805 or smaller, in parallel with a 10 µF polarized tantalum or ceramic. You can probably omit the 10 µF cap, or replace it with something smaller, if you are concerned only about high-frequency noise.
1. If you need to compensate for long-term supply deviations that will require large amounts of stored charge, you may need to give each IC an additional larger capacitor, say 47 µF.
1. Locate the high-frequency ceramic caps as close to the power pin as possible, and use short traces and vias to minimize parasitic inductance and resistance. (within .3" of power pin.) The location of larger capacitors intended for low-frequency bypassing is not quite as critical, but these also should be close to the IC—within a half-inch or so.
## Arduino Based Simulator Interface System (ABSIS) Requirements
### ABSIS Nano
1. Controller: Arduino Nano
1. Comm In: RS485 Slave (TX/RX0)
1. Comm Out: N/A
1. Power: ABSIS PWR Bus
1. Library: As required for components.
1. Function: Breaks out Nano I/O for easy wiring of pit. 12V I/O Accessory boards may be wired to digital outputs to support 12V components (solenoids, etc.) Requires jumper/DIP Switch to support disabling RS485/enabling USB for programming purposes.
### ABSIS Mega
1. Controller: Arduino Mega
1. Comm In: RS485 Slave (TX/RX0)
1. Comm Out: N/A
1. Power: ABSIS PWR Bus
1. Library: As required for components.
1. Function: Breaks out Mega I/O for easy wiring of pit. 12V I/O Accessory boards may be wired to digital outputs to support 12V components (solenoids, gauge servos/steppers, etc.) Requires jumper/DIP Switch to support disabling RS485/enabling USB for programming purposes.
### ABSIS RS485 Bus Master (Mega)
1. Controller: Arduino Mega
1. Comm In: USB
1. Comm Out1: RS485 Master (D2/TX1/RX1)
1. Comm Out2: RS485 Master (D3/TX2/RX2)
1. Comm Out3: RS485 Master (D4/TX3/RX3)
1. Power: ABSIS PWR Bus (Vin: 12V)
1. Library: As required for components.
1. Function: Breaks out Mega I/O for easy wiring of pit. 12V I/O Accessory boards may be wired to digital outputs to support 12V components (solenoids, gauge servos/steppers, etc.) Requires jumper/DIP Switch to support disabling RS485/enabling USB for programming purposes.
### ABSIS Backlighting Controller
1. Controller: Arduino Mega
1. Comm In: USB
1. Comm Out: ABSIS Backlighting Bus
1. Power: ABSIS PWR Bus
1. Library: FastLED
1. Function: Breaks out all PWM pins to standard ABSIS Backlight Bus. Utilizes direct PC comms via USB at the top level, runs Backlighting Bus to each console.
### 12V Output Drivers
- TBD - May use COTS 12V Relay Modules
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