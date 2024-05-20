For increased protection of the different sensors, a mini isolation card has been created.

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/hardware/module_uart_isolator/uart_isolator_3d_view.png" width="250" /> |
| :-----------------------: |
It is placed at the level of the UART locations of the main card.
| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_wk2168_output.png" width="300" /> |


Two choices are possible for the power supply of the second part of the isolation chip.

> [!IMPORTANT]
it will necessarily be necessary to place a Jumper otherwise nothing will work

- Choice 1:
 The sensor does not have voltage (5V or 3V3) EX: JKBMS

it can therefore be connected to the JST XH 2.5 terminal blocks at the bottom of the card (in the same location as the chosen UART).

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_uart_output.png" width="600" /> |

All you need to do is connect TX>TX RX>RX and GND>GND. (the TX>RX crossover is done on the PVBRAIN board)

And placed a jumper as in the image below.

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_isolator_jkbms.png" width="500" /> |



- Choice 2:
The sensor has voltage (5V or 3V3) EX: SMARTSHUNT VICTRON.

It must therefore be connected to the JST PH 2.0mm terminal blocks on this insulator.


All you have to do is connect the 5V or 3V3> to the 5V pin then TX>TX RX>RX and GND>GND. (the TX>RX crossover is done on the PVBRAIN board)

And placed a jumper like in the image below.

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_isolator_Victron.png" width="500" /> |


A 3rd choice is possible for sensors that need a power supply Ex: Pzem004t V3


You will need a double jumper or shunt the 3 pins as below

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_isolator_pzem.png" width="500" /> |

it can therefore be connected to the JST XH 2.5 terminal blocks at the bottom of the card (in the same location as the chosen UART).

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_uart_output.png" width="600" /> |

All you need to do is connect TX>TX RX>RX and GND>GND. (the TX>RX crossover is done on the PVBRAIN board)

> [!IMPORTANT]
The DC/DC isolation module only outputs a voltage of 3V3,the sensor will only be supplied with 3V3








