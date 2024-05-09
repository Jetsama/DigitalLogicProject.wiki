
Other than the gates we have to include inputs and outputs for the student to interact with while learning digital logic. Some of these IO includes switches, buttons, lights, and 7 segment displays. Custom or new IO can be created using the standards of the board and gates.


***
## Inputs

* Toggle Switches

* Push Buttons

* Rotary Switch

## PCB Board

<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/d0e3f332-9414-4323-bea8-7443a62947e6" width="400">


Rocker Switch/Button: (only one output is used)


<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/1d7fe1af-3e4b-409d-bf8c-7938442d8859" width="400">

Rotary Switch: (four outputs)


<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/1ca98172-9823-420b-be57-ba1e29bf44ce" width="400">

The inputs PCB has a SR latch for debouncing the inputs. This actually caused the PCB to be usable because of a mistake in the circuit design. This is because the Reset is always grounded. This is an issue that will be resolved before full version 1 release.

## Outputs

* Seven Segment Display
> This will need to use a binary to hex converter rather than the standard binary to decimal converter ics. Also a small switch to decide between using a 4 bit binary number or using the 8 standard pins. (Because of sizing constraints, the switch was not able to be added to this board)

<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/2c2e967b-172e-4a4d-a186-53074ec99333" width="400">

There are many issues with floating inputs that may be fixable via better soldering of the full bridge rectifier. Otherwise pulldown resistors will be necessary.

### Design Notes:
The PCB has an MCU that uses a lookup table to set the seven segment output pins.
The MCU must swap back and forth between the first digit and the second digit.
The MCU's Reset pin is connected to the A of the seven segment display. This is a problem as it requires a blown fuse to use as GPIO. This removes the ability to reprogram after the fuse is blown.
The programming can be done in mass using the custom programmer and the PCB edge connectors.

<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/16a10ad8-16bf-41cc-87b4-2890591b9a27" width="400">
