The main goal of the project is to help teach students about logic gates in a hands on approachable manner. To do this logic gates have been transformed from symbols to physical representations of those symbols. This is done with a PCB and a 3D printed casing.

***

All gates will use the following specifications (this allows all 2 input 1 output gates to use same PCB):
* Use the standard DBV5 package pictured below.
* Use LEDs to show current state of inputs and outputs
* Use [TI LVC](https://www.ti.com/lit/ug/scba010/scba010.pdf?ts=1705953332253&ref_url=https%253A%252F%252Fwww.google.com%252F) parts

![image](https://github.com/Jetsama/DigitalLogicProject/assets/84877315/493fc9b2-6f1d-4d90-8003-106a1f3e61ed)
* Use two 5mm [Snap Button](http://www.gondola.co.jp/en/pdf/1-1standardsnap.pdf#toolbar=0) spaced 16mm apart.
* 3D modeled casing that resembles the symbol associated with the gate


***

The current logic gates planned with design are as follows:

| Gate  | PCB | Color | Part | Cost|
| ------------- | ------------- | ------------- | ------------- | ------------- |
| AND  | 2I1O | ![#FF0000](https://placehold.co/15x15/FF0000/FF0000.png) `Red`| [SN74LVC1G08](https://www.ti.com/lit/ds/symlink/sn74lvc1g08.pdf?ts=1706003585421&ref_url=https%253A%252F%252Feu.mouser.com%252F)| $0.025 @1ku|
| OR | 2I1O | ![#00B500](https://placehold.co/15x15/00B500/00B500.png) `Green` | [SN74LVC1G32](https://www.ti.com/lit/ds/symlink/sn74lvc1g32.pdf?ts=1706027313009&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FSN74LVC1G32)| $0.025 @1ku|
| XOR | 2I1O | ![#f3ff08](https://placehold.co/15x15/f3ff08/f3ff08.png) `Yellow` | [SN74LVC1G86](https://www.ti.com/lit/ds/symlink/sn74lvc1g86.pdf?ts=1706004455918&ref_url=https%253A%252F%252Flv.mouser.com%252F)|
| NOT  | 1I1O | ![#0047AB](https://placehold.co/15x15/0047AB/0047AB.png) `Blue`  | [SN74LVC1GU04](https://www.ti.com/lit/ds/symlink/sn74lvc1gu04.pdf?ts=1705999845414&ref_url=https%253A%252F%252Fwww.google.com%252F)|
| NAND | 2I1O | ![#ad63ad](https://placehold.co/15x15/ad63ad/ad63ad.png) `Purple` | [SN74LVC1G00](https://www.ti.com/lit/ds/symlink/sn74lvc1g00.pdf?ts=1706025822934&ref_url=https%253A%252F%252Fwww.mouser.de%252F)| $0.023 @1ku|
| NOR | 2I1O | ![#4ababa](https://placehold.co/15x15/4ababa/4ababa.png) `Teal` | [SN74LVC1G02](https://www.ti.com/lit/ds/symlink/sn74lvc1g02.pdf?ts=1705997658890&ref_url=https%253A%252F%252Fwww.ti.com%252Fsitesearch%252Fen-us%252Fdocs%252Funiversalsearch.tsp%253FlangPref%253Den-US%2526searchTerm%253DSN74LVC1G02DCKR%2526nr%253D9)| $0.024 @1ku |
| XNOR | 2I1O | ![#ffc821](https://placehold.co/15x15/ffc821/ffc821.png) `Orange` | NO LVC EQUIVALENT   |
| Mux | MUX | ![#405F40](https://placehold.co/15x15/405F40/405F40.png) `Pine` | [SN74LVC2G157](https://www.ti.com/lit/ds/symlink/sn74lvc2g157.pdf?ts=1706627511592) |


A note for future reference is that almost all gates can be modeled with a [CONFIGURABLE MULTIPLE-FUNCTION GATE](https://www.ti.com/lit/ds/symlink/sn74lvc1g97-q1.pdf?ts=1706029164839&ref_url=https%253A%252F%252Fwww.ti.com%252Flogic-voltage-translation%252Flogic-gates%252Fproducts.html) rather than separate parts. This could be used with jumpers to create the exact same part with different features. I do not feel that is a valid methodology at this time because that many jumper wires may impact the high speed performance or increase the chance of manufacturing issues.

***

For all 2 input to 1 output gates (AND,OR,XOR,etc) we can use the same PCB with the only change being the IC that is placed on the board.

## Designs
Original design Layout:

<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/b591a1a1-63fe-4b51-9a92-c440f129ec4a" width="700">

Rev1 PCBs

<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/65fddf3a-d67e-4bbe-b878-b05f4acdc4c1" width="700"><br>


<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/366ef77c-2b6c-4bff-9a83-6a8f3e08ea72" width="400">
<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/84e2b039-c991-49c1-930d-88af94aeb999" width="400">


Rev2 PCBs

<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/824bfbb9-1cc2-4d8b-b3f8-c92ecd5a6a16" width="700"><br>

<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/32e95b05-6153-4fe9-ba05-17318a8d1c37" width="400">

<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/83ba8411-7ace-45e7-a9be-4b9092981c0e" width="400">

The 3D model of the standard Gate PCB

![image](https://github.com/Jetsama/DigitalLogicProject/assets/84877315/47847083-6423-49dc-a980-587e45194bb8)

## Version 1 Gates: (excluding MUX)

![IMG_3565](https://github.com/Jetsama/DigitalLogicProject/assets/84877315/ff0014fa-ce0e-4249-aaa5-e0ba675b3c8b)
## Constraints:

Using the base locations in this simple diagram, we can define the locations of all important parts.
The grid changed to being 16mm spaced rather than 15mm. This is because the smallest allowed size for paneling is 15mm. (need offsets between pieces) 




The current constraints on the gate PCB design are as follows:
* 0 offset for outline (there used to be an outline)
* Pins are x located 2mm off of outline (i.e. the left pins are located at x:142)
* Pins are y located equally spaced apart and for a 2 input gate are spaced as if there were 3 inputs (i.e. 2.5mm from base location for 2 or 3 input gate)
* Inputs use a 1 pin header and Outputs use a 3 pin header
* LEDs are x located 8.5mm off of outline
* LEDs are y located equally spaced based on pins (ex for 2 pin the offset is 3.75mm)
* The screw hole is located in the dead center of the PCB (x:155y:87.5)
* The edge cuts are 8mm in and are sized at 3mm wide and 1mm tall (so on gate PCB the rectangle is x:147.5y:80 to x:150y:81)

Other gate PCBs are required because of the MUX gate. Originally the not gate was given its own PCB because the NOT gate has 1 input rather than 2 and requires a different footprint than the standard 2 input gates. This was solved in the Gate PCB rev 2. The MUX still requires a PCB because it has 3 inputs and requires a different footprint from the standard gates. 

NOT Gate PCB

<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/f81bf932-31f4-481c-ab6d-6a4e8986c879" width="400">
<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/c19984dd-ad00-40e8-8dd1-f504fb4f5965" width="400">


MUX Gate PCB

<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/baf0e4c0-8e21-43bc-892a-7440329bd4a8" width="400">
<img src="https://github.com/Jetsama/DigitalLogicProject/assets/84877315/41c2b3bd-d558-4e7a-ba2d-5b4af9882835" width="400">



