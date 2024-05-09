# Welcome to the Digital Logic Project wiki!

\
The project will document the design of a physical digital logic learning aid for students and teachers with the goal that it can be manufactured by anyone. The goal is to make it easy enough to manufacture and cost effective without sacrificing basic performance.


# The main portions of project are:
## Digital Logic Gates/Inputs:

All digital logic gates and inputs can be placed on the board in any configuration without students worrying about the power or the IC  inside them. Each part has lights on all inputs and outputs for easy debugging and more solid understanding of what the circuit is doing.

For more information check the [Wiki page on the gates](https://github.com/Jetsama/DigitalLogicProject/wiki/Gate-Design)

## Board:

The board powers all of the logic gates, inputs, and outputs that the student will use. The board currently is made out of PCBS connected to each other but eventually 2 pieces of sheet metal with an insulator in the middle will be used for manufacturing. Each gate has at least 2 of power connections which connect to the board.

For more information check the [Wiki page on the board](https://github.com/Jetsama/DigitalLogicProject/wiki/Board-Design)

## Booklet:

The booklet will go through the design and logic behind basic building blocks of digital logic and computers. It will include puzzles and problems for the student to solve and create adders, multiplexers, decoders, and eventually the Arithmetic logic unit (ALU). It will be created using drawIO for diagrams and latex for organization.

## Version 1 Example
<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/0da01723-2d15-4259-9d06-0e5036128c86" width="400">
<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/d62de7e5-9a86-4d2f-86e0-6ec05e3ca49d" width="400">

This shows the first working version that was created. It has many issues due too floating inputs and because the input PCB was incorrect there is no way of inputting other than using gates.
This design shows a simple gated NOR Latch. At the bottom we are using the two OR gates for propigating the signal of Enable and Data. The AND and NOT gates are used to get logic high and logic low. 



