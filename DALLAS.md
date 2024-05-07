The PvBrain has 4 locations to use [Dallas](https://s.click.aliexpress.com/e/_DnPfGbR) probes also known as `DS18B20`.

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_dallas.png" width="250" /> |
| :-----------------------: |

It is possible to add more dallas by wiring several to the same PvBrain connector.<br/>
The recommended [resistance](https://s.click.aliexpress.com/e/_DefyZ8R) value is 4.7kΩ.

- Dallas uses ESP pin GPIO47.

It is necessary to replace the address with that of your own dallas.<br/>
To do this, before declaring your sensor, look at your logs, you will obtain something like this:
| <img src="https://github.com/SeByDocKy/pvbrain2/assets/82636574/17632b70-db2b-45ba-836e-78504c33a534" width="500" /> |
| :-----------------------: |

Now we can add the individual sensors to our configuration:
```
sensor:
  - platform: dallas
    address: 0xA40000031F055028
    name: pvbrain2_dallas_1
    id: dallas_1
  - platform: dallas
    address: 0xDD0000031EFB0428
    name: pvbrain2_dallas_2
    id: dallas_2
  - platform: dallas
    # ...
```
The platform `dallas:` is already defined by default on the pvbrain. The configuration file is located in [pvbrain2/base/device_base.yaml](https://github.com/SeByDocKy/pvbrain2/blob/main/pvbrain2/base/device_dallas.yaml)
```
# This is already present by default if the `device_base` package is included in your pvbrain2.yaml:
dallas:
  - id: dallas_hub
    pin: GPIO47
```