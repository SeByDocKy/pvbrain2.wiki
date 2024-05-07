The PvBrain can be equipped with a choice of a two-color LED or two single-color LEDs.

| <img src="https://github.com/SeByDocKy/pvbrain2/blob/main/pictures/pvbrain_view_bicolor_led.png" width="500" /> |
| :-----------------------: |

The two LEDs are declared in the [base code](https://github.com/SeByDocKy/pvbrain2/blob/main/pvbrain2/base/device_base.yaml) and use the "status_led" platform.

> [!NOTE]
> The two LEDs can be used in your automation independently, but if an error is present in the logs, priority will be given to "status_led" and it will >flash to notify you of the presence of a problem.

- The LEDs use the ESP pin GPIO01 and GPIO02.

