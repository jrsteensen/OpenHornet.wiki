# Electronics Redesign Requirements
## General Requirements
1. All SMD Components should be on one side of PCB to facilitate ordering PCBs pre-fabbed.
1. Utilize JLCPCB components wherever possible to facilitate fabrication.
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
   1. ABSIS Standard Data Bus
      - RS485 (via MAX487)
      - Usage: A, B, GND (3 wire)
      - Straight Male Connector:
      - RA Male Connector:
      - Female Connector (Cable Side):
   1. ABSIS Standard Power Bus
      - Usage: 3.3V, 5V, 12V, GND
      - Straight Male Connector:
      - RA Male Connector:
      - Female Connector (Cable Side):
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