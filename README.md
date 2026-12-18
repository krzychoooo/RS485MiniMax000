# Isolated module RS485MiniMax000

## General information about the module.   

* The module solves the problem of data transmission over longer distances.
* The module facilitates the implementation of a MODBUS bus.
* The module features galvanic isolation.
* This module is based on ST485 and TLP2345 chips.
* Supply voltage: 5V. If you are using 3.3V logic, connect a 3.3V power supply to pin no. 6 (3.3V). If you are using 5V logic, connect a 5V power supply to pin no. 6 (labeled 3.3V).
* Outputs protected by a special TVS-type diode.
* Features a terminating resistor that can be connected via a jumper JP3
* Failsafe (biasing) resistors in an RS-485 system force a specific logic state (typically a high state, or "1") on lines A and B when no transmitter is active or the line is open-circuited. This prevents the receiver input from "floating" near 0 V and picking up random noise. Connected via a jumper JP4, JP5
* If you do not install a voltage converter, you must supply 5V from an external source to pins 1 (5VOUT) and 2 (GNDOUT).
* If you are mounting the module vertically, install right-angle connectors J1 and J3.
* If you are mounting the module horizontally, install the vertical connectors J1, J3, J4, and J5.
* Module dimensions 41.5mm x 28mm
   
Schematic:   
<picture><img src="img/sch.PNG" style="border: 4px solid grey"></picture>   
Real foto:   
<picture><img src="img/real.png" style="border: 4px solid grey"></picture>    

## Kicad library.
[KicadLibrary](https://github.com/krzychoooo/KicadLibrary)   
Kicad symbol:   
<picture><img src="img/symbol.PNG" style="border: 4px solid grey"></picture>   
Kicad footprint:   
<picture><img src="img/footprint.PNG" style="border: 4px solid grey"></picture>   
Kicad pcb:
<picture><img src="img/RS485MiniMax000_T2.png" style="border: 4px solid grey"></picture>
<picture><img src="img/RS485MiniMax000_T1.png" style="border: 4px solid grey"></picture>
<picture><img src="img/RS485MiniMax000_B1.png" style="border: 4px solid grey"></picture>