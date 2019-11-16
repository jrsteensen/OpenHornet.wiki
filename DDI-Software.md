DDI Software Requirements

General Software Requirements:
* The programming language for single PCB sketches shall be Arduino C.
* There shall be one single sketch for each PCB.
* The single sketch software shall be integrated into the rest of the OH Software ecosystem.
* The sketches shall be named according to OH nomenclature.
* The sketch shall send and receive commands via DCS-bios.
* The sketch shall be able to communicate with other PCB’s via RS487 interface.
* The sketch shall follow the following our own style guidelines https://github.com/jrsteensen/OpenHornet/blob/master/STYLEGUIDE.md
* The sketch shall be version controlled via the OH github repository.
* The sketch shall be structured, using functions.
* All recurring functions who are used in more than one sketch shall be put into one single OH library.
* The sketch shall have a short hand written documentation according to XYZ template
* The sketch shall have an automatically generated API documentation who is created using Doxigen.
* The sketch shall undergo rigorous testing before release.

## Sketch specific Requirements
* This sketch shall run on the custom Arduino Nano based DDI Shield and command the custom DDI Button Board.
* This sketch shall have the name 1A3A (Left DDI/RS485 Address: 2) or 1A6A (Right DDI/RS485 Address: 5)
* This sketch shall handle the following hardware components:
    * 20x tactile buttons (output).
    * 2x potentiometers (output).
    * 1x 3 pos rotary switch (output).
