The board is easily expandable and customizable. The standards are below:
* Each power button in 16mm away from its neighbor
* Every other pin is powered with GND or VCC
> This allows any gate connected to the board to guarantee power
* 5V Micro USB / USB A connectors for supplying power to board
* There is a mosfet that controls voltage to the power grid (in case of short it disables power)
* MCU on chip can get inputs and set outputs for testing circuits


***
## PCB Design:


The easiest way to create the board (and the version planned in rev1) is to use a PCB with all the connections. This is because no manufacturing has to be done by the school or individual. This is most likely less cost effective than creating a manufactured board from raw materials.

The PCB design contains a 6 by 6 pin grid and connects to itself to create a larger board. Each board is a copy and contains the connections for 5 volt power via barrel connection but this is only uses on one of the boards.

![](https://github.com/Jetsama/DigitalLogicProject/blob/main/Diagrams/MultiPCBBoardDesign.drawio.png)

Most Basic Design:

![image](https://github.com/Jetsama/DigitalLogicProject/assets/84877315/193c524c-174c-42e6-ba76-3853a8a21c9d)
![image](https://github.com/Jetsama/DigitalLogicProject/assets/84877315/8e1c1c2e-6d3f-4de5-b0f7-2ec317d12c75)

Updated Design:

![image](https://github.com/Jetsama/DigitalLogicProject/assets/84877315/2c0179a3-0df5-4e42-87d8-ef894352e38d)
![image](https://github.com/Jetsama/DigitalLogicProject/assets/84877315/e205a8d6-f39a-434c-9b9d-7debd171a101)

<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/bc3ab162-8d8d-4db0-b3ca-33dbc1220496" width="400">

## Updates for REV 2
* Add mounting holes that allow the PCB to be screwed into a plastic sheet that would sit below.
* Fix LED placement for output 4
* Add pulldown resistors on Rotary Switch outputs
* Add pulldown resistors to INPUTS on right hand side
* Add power indicator LED (board power to see status of short circuit protection)
* Buy stencil for placing all the power buttons at consistent distance
* Fix bottom power pin header connectors to be inline
* Update Micro USB footprint or make easily replaceable (via scripts that take in BOM?)

More updates can be seen in the issues tab of the repository.

## Manufacturing board

The planned way of creating the board for large scale manufacturing uses metal sheets rather than PCBs. This will hopefully reduce costs and provide a stronger more reliable board.