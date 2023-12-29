The main goal of the project is to help teach students about logic gates in a hands on approachable manner. To do this logic gates have been transformed from symbols to physical representations of those symbols. This is done with a PCB and a 3D printed casing.

***

All gates will use the following specifications (this allows all 2 input 1 output gates to use same PCB):
* Use the standard DBV5 package pictured below.
* Use LEDs to show current state of inputs and outputs

![image](https://github.com/Jetsama/DigitalLogicProject/assets/84877315/493fc9b2-6f1d-4d90-8003-106a1f3e61ed)
* Use two 7mm [Snap Button](http://www.gondola.co.jp/en/pdf/1-1standardsnap.pdf#toolbar=0) spaced 15mm apart.
* 3D modeled casing that resembles the symbol associated with the gate


***

The current logic gates planned with design are as follows:

| Gate  | PCB | Color | Part |
| ------------- | ------------- | ------------- | ------------- |
| AND  | 2I1O | ![#FF0000](https://placehold.co/15x15/FF0000/FF0000.png) `Red`| [SN74LVC1G32DBVR](https://www.ti.com/lit/ds/symlink/sn74lvc1g32.pdf?HQS=dis-mous-null-mousermode-dsf-pf-null-wwe&ts=1703849508616&ref_url=https%253A%252F%252Fwww.mouser.co.uk%252F)|
| OR | 2I1O | ![#00B500](https://placehold.co/15x15/00B500/00B500.png) `Green` | [Undecided]()|
| XOR | 2I1O | ![#f3ff08](https://placehold.co/15x15/f3ff08/f3ff08.png) `Yellow` | [Undecided ]()|
| NOT  | 1I1O | ![#0047AB](https://placehold.co/15x15/0047AB/0047AB.png) `Blue`  | Undecided  |
| NAND | 2I1O | ![#ad63ad](https://placehold.co/15x15/ad63ad/ad63ad.png) `Purple` | Undecided  |
| NOR | 2I1O | ![#4ababa](https://placehold.co/15x15/4ababa/4ababa.png) `Teal` | Undecided  |
| XNOR | 2I1O | ![#ffc821](https://placehold.co/15x15/ffc821/ffc821.png) `Orange` | Undecided   |
| Mux | MUX | ![#405F40](https://placehold.co/15x15/405F40/405F40.png) `Pine` | Undecided |


***

For all 2 input to 1 output gates (AND,OR,XOR,etc) we can use the same PCB with the only change being the IC that is placed on the board.


![image](https://github.com/Jetsama/DigitalLogicProject/assets/84877315/366ef77c-2b6c-4bff-9a83-6a8f3e08ea72)
![image](https://github.com/Jetsama/DigitalLogicProject/assets/84877315/84e2b039-c991-49c1-930d-88af94aeb999)

The 3D model of the standard Gate PCB

Other gate PCBs are required because of the NOT and MUX gates. The NOT gate has 1 input rather than 2 and requires a different footprint than the standard 2 input gates. The MUX requires 3 inputs and requires a different footprint from the standard gates. 