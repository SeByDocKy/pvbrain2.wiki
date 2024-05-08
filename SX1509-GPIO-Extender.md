The PvBrain has 2 slots to use GPIO Extender [SX1509](https://s.click.aliexpress.com/e/_DC6ZHuN).<br/>
The SX1509 manages I/O and PWM contacts and works in I2C.

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_sx1509.png" width="600" /> |
| :-----------------------: |

It communicates via I2C.
  - SDA = GPIO8
  - SCL = GPIO9
> Slot **`0`** is provided for the SX1509 with address **`0x3E`**.<br/>
> Slot **`1`** is provided for the SX1509 with address **`0x3F`**.

Its configuration file is located in the [pvbrain2/base](https://github.com/SeByDocKy/pvbrain2/tree/main/pvbrain2/base) folder and is included in the [device_base.yaml](https://github.com/SeByDocKy/pvbrain2/blob/main/pvbrain2/base/device_base.yaml) package base.

In the [device_sx1509.yaml](https://github.com/SeByDocKy/pvbrain2/blob/main/pvbrain2/base/device_sx1509.yaml) it is defined like this:
```
sx1509:
  - id: sx1509_hub0
    address: 0x3E
    i2c_id: i2c1_bus
    
  - id: sx1509_hub1
    address: 0x3F
    i2c_id: i2c1_bus

  # - id: sx1509_hub2
  #   address: 0x70
  #   i2c_id: i2c1_bus

  # - id: sx1509_hub3
  #   address: 0x71
  #   i2c_id: i2c1_bus
```
> [!NOTE]
> On the PvBrain `Rev1.0`, the top row of the SX1509-0 slot is not connected to the ESP!

| Top Side             | Bottom Side With Pin | Bottom Side no Pin   |
| :------------------: | :------------------: | :------------------: |
| <img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/f17d9848-8c42-4ecb-8fc3-f959904e8f39" width="300" /> | <img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/d18d6ce7-0e96-47c3-bc50-24f6a07f1165" width="271" /> | <img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/4f5a1b47-f48e-410a-9a95-9239a97331a8)" width="300" /> |

### How to modify the address of the SX1509?
The change of address of the SX1509 is carried out on its lower side.

By default when nothing is done, its address is **`0x3E`**.

To change address, it will be necessary, depending on the case, to cut the tracks connecting **`ADDx`** to **`GND`**.
| [<img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/8ee2fc2a-1d6f-4e52-8293-a140665a2447" width="300" />](https://github.com/SeByDocKy/pvbrain2/assets/82636574/8ee2fc2a-1d6f-4e52-8293-a140665a2447) | [<img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/c098f321-9d91-4dc9-a075-c07f9db0181e" width="350" />](https://github.com/SeByDocKy/pvbrain2/assets/82636574/c098f321-9d91-4dc9-a075-c07f9db0181e) |
| :-----------------------: | :-----------------------: |

The 4 possible addresses:
| 0x3E | 0x3E |
| :--: | :--: |
| [<img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/520ebc22-2b16-4b22-85fd-976a88e6c476" width="300" />](https://github.com/SeByDocKy/pvbrain2/assets/82636574/520ebc22-2b16-4b22-85fd-976a88e6c476) | [<img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/1c744194-c5f4-4672-b84c-9bf1071f76d2" width="300" />](https://github.com/SeByDocKy/pvbrain2/assets/82636574/1c744194-c5f4-4672-b84c-9bf1071f76d2) |
| By default | No cut or weld |

| 0x3F | 0x70 | 0x71 |
| :--: | :--: | :--: |
| [<img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/6a266988-ebad-4fc9-b23f-31e75da59313" width="300" />](https://github.com/SeByDocKy/pvbrain2/assets/82636574/6a266988-ebad-4fc9-b23f-31e75da59313) | [<img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/b7a83886-d803-421e-8fd3-0aeb91b4f13a" width="300" />](https://github.com/SeByDocKy/pvbrain2/assets/82636574/b7a83886-d803-421e-8fd3-0aeb91b4f13a) | [<img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/e5ad3812-3419-4646-8a2f-e0e010286ae4" width="300" />](https://github.com/SeByDocKy/pvbrain2/assets/82636574/e5ad3812-3419-4646-8a2f-e0e010286ae4) |
| Cut and weld only ADD0 | Cut and weld only ADD1 | Cut and weld ADD0 and ADD1 |

In this example, the SX1509 is at address **`0x3F`**:
| [<img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/e5370a73-2848-405f-b11b-cdeb7cafb273" width="400" />](https://github.com/SeByDocKy/pvbrain2/assets/82636574/e5370a73-2848-405f-b11b-cdeb7cafb273) |
| :-----------------------: |
> [!IMPORTANT]
> After your soldering, make sure using a [multimeter](https://s.click.aliexpress.com/e/_DEW4rMR) in continuity mode that it is not connected to GND.<br/>
> If the connection to GND is still present, cut the track that connects it again and retest for continuity.

**Good to know :**
> The PvBrain already has a pullup on the I2C used by the SX1509.<br/>
> But for your other projects, note that it is possible to activate an internal pullup by soldering these three points together:
> | [<img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/63101b4d-324c-4d2b-ae0a-9484a73d2a73" width="300" />](https://github.com/SeByDocKy/pvbrain2/assets/82636574/63101b4d-324c-4d2b-ae0a-9484a73d2a73) |
> | :-----------------------: |

> [!TIP]
> **... at the end:**
> 
> To plug 4 SX1509 on the PvBrain, it is possible to use this tip:
> | [<img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/5b86a1d6-8e93-4c67-a43f-9dbe05f5f5fa" width="300" />](https://github.com/SeByDocKy/pvbrain2/assets/82636574/5b86a1d6-8e93-4c67-a43f-9dbe05f5f5fa) | [<img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/81f64267-b4df-4aa9-b919-5f85b3aee88e" width="300" />](https://github.com/SeByDocKy/pvbrain2/assets/82636574/81f64267-b4df-4aa9-b919-5f85b3aee88e) | [<img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/0f6003f7-5b4e-4390-ba8a-cbe0ae5d694c" width="300" />](https://github.com/SeByDocKy/pvbrain2/assets/82636574/0f6003f7-5b4e-4390-ba8a-cbe0ae5d694c) |
> | :-----------------------: | :-----------------------: | :-----------------------: | 
> 
> Be careful, the `!INT` and `!RST` pins must not be soldered to the top card!