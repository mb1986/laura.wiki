# Laura Communicator

## Hardware

### Display

Requirements:

* low-power
* small (about 4.2")

### Power
* battery AA
* pill battery

### Schematic

```
                      +-------------+
                      |  External   |
                      | Application |
                      +-------------+
                           
                            ^ ^
                            / / BLE
                            ` `

 +-------------+        +---------+       +-----------+
 |             |  UART  |         |  SPI  |           |
 | LoRa Module |========|  ESP32  |=======|  Display  |
 |             |        |         |       |           |
 +-------------+        +---------+       +-----------+
                             ||
                             || USB
                             ||
                       +------------+
                       |            |
                       |  Keyboard  |
                       |            |
                       +------------+
```

## TBD

* keyboard