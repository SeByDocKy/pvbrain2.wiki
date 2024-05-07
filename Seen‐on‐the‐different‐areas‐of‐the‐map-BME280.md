The PvBrain2 has a location to use a [BME280](https://s.click.aliexpress.com/e/_DFcNAw5), the latter allows you to retrieve __*temperature*__, __*humidity*__ and __*pressure*__ information.

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_bme280.png" width="500" /> |
| :-----------------------: |

It communicates via I2C.
  - SDA = GPIO8
  - SCL = GPIO9

Its configuration file is located in the [environmental](https://github.com/SeByDocKy/pvbrain2/tree/main/pvbrain2/environmental) folder.

In the [pvbrain2.yaml](https://github.com/SeByDocKy/pvbrain2/blob/main/pvbrain2.yaml) it is defined like this:
```
  bme_280_1: !include
    # url: ${git_url}
    # refresh: 0s
    file: pvbrain2/environmental/bme280/device_bme_280.yaml
    vars:
      bme_280_name: 'bme280'
      bme_280_address: '0x76'
      bme_280_i2c_bus: i2c1_bus
      bme_update_interval: '5s'
```

It is possible to modify its I2C address by soldering on the back of the pvbrain card:
- Center to top = 0x76
- Center to bottom = 0x77
> By default without any soldering, the address is 0x76.

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_bme280_change_address.png" width="500" /> |
| :-----------------------: |

Be careful, do not confuse [BM-**E**-280 and BM-**P**-280](https://s.click.aliexpress.com/e/_DFcNAw5)!

| <img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/1f6d9194-3708-40ba-9b76-f7a2bbf052b0" width="500" /> |
| :-----------------------: |

The BMP model should also work with pvbrain (it does not have *humidity* information) but has not been tested.