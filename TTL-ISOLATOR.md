For a better **electrical protection** of any **UART TTL** devices plugged into the PVbrain2, a mini-isolation card has been created.

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/hardware/module_uart_isolator/uart_isolator_3d_view.png" width="600" /> |
| :-----------------------: |

It can be placed to any of the 8 below UART locations, numeroted UART0 up to UART7 on the board (need to be plugged into the external pin's columns as the isolated RS232 module, it shares the same footprint).

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_wk2168_output.png" width="600" /> |
| :-----------------------: |

<br/>

## How to use it?
Two choices are possible for the power supply of the second part of the isolation chip.

> [!IMPORTANT]
it will be necessarily to place at least one jumper onto the card otherwise nothing will work

### Choice 1:
The sensor does **not have** voltage `5V or 3V3` (eg. [JKBMS](https://s.click.aliexpress.com/e/_DEhOiiT))

It can therefore be connected thanks to a [JST XH 2.5](https://s.click.aliexpress.com/e/_DFD76FX) plug at the bottom of the card (correspondly to the chosen UART).

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_uart_output.png" width="600" /> |
| :-----------------------: |

All you need to do is to wire:

```
               PVBRAIN
        ┌────  INTERNAL  ────┐          TTL-TTL                
┌──────────┐             ┌──────────┐             ┌────────────┐
│          │<TX-------RX>│          │<TX-------TX>|            |
│ PVBRAIN  │<RX-------TX>│    TTL   │<RX-------RX>|   DEVICE   |
│          │<----GND---->│ ISOLATOR │<----GND---->|            |
│          │     3V3---->│          |<----5V      |            |
└──────────┘             └──────────┘             └────────────┘
```

- The `TX<-->RX` crossover is done directly in practice via the PVBRAIN2 board.

And placed a jumper as depicted below:

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_isolator_jkbms.png" width="600" /> |
| :-----------------------: |

### Choice 2:
**The sensor has voltage (5V or 3V3)** (eg. [SMARTSHUNT VICTRON](https://amzn.to/4bz6YEY))

**It must therefore be connected to the [JST PH 2.0mm](https://s.click.aliexpress.com/e/_DlzXwAj) terminal blocks on this insulator**.

All you have to do is connect the `5V or 3V3`.
- To the 5V pin then `TX-->TX`, `RX-->RX` and `GND-->GND`.
- The `TX<-->RX` crossover is done on the PVBRAIN board.

And placed a jumper like in the image below:

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_isolator_Victron.png" width="600" /> |
| :-----------------------: |


### A 3rd choice is possible:
For sensors that need a power supply (eg. [Pzem004t V3](https://s.click.aliexpress.com/e/_DlLiYeN))

You will need a double jumper or shunt the 3 pins as below:

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_isolator_pzem.png" width="600" /> |
| :-----------------------: |

It must therefore be connected to the [JST PH 2.0mm](https://s.click.aliexpress.com/e/_DlzXwAj) terminal blocks on this insulator.

All you need to do is connect `5V-->3v3` of sensor `TX-->TX`, `RX-->RX` and `GND-->GND`. 
- The `TX<-->RX` crossover is done on the PVBRAIN board.

<br/>

> [!NOTE]
The DC/DC isolation module outputs only 3V3/1A to power the sensor connected with








