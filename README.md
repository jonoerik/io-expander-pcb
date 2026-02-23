# TCA9555 IO Expander PCB

## Assembly
* If daisy-chaining multiple boards, only place R1 and R2 on one board.
* R6 is only required if using the interrupt pin output of the board.
* A0, A1, and A2 solder jumpers are used to set the configurable I2C address bits for the TCA9555 chip. On each board, for each A* bit, solder across either the 0 or the 1 jumper. For bits set to 1, ensure the adjacent A3/A4/A5 is also placed.
* J1 and J2 use the STEMMA QT I2C pinout, and can be used to daisy chain up to 8 of these boards.


![circuit schematic](images/schematic_01.png)
![circuit schematic](images/schematic_02.png)
![PCB layout](images/pcb.png) ![render of assembled PCB](images/pcb_render.png)
