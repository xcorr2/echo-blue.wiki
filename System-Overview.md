# System Design/Architecture
## Hardware architecture
""INSERT BLOCK DIAGRAM/FLOW CHART""

## Sensor Integration
| Sensor | Purpose | Data Required | Interface |
|-------|-----|---------| ------- |
| Accelerometer | Recognise gestures for speaker volume changes | Movement detection through changes in velocity | GPIO pins |
| RTL-SDR | Capture audio broadcasts | Radio frequencies | Bluetooth broadcasts |


## Communication
| Transmitting Device | Receiving Device | Transmission Protocol |
|-------|-----|---------|
| M5 Core2 | nrf52840dk | bluetooth |
| GUI (?) | sdr | ? | # for tuning, what protocols and which devices has the gui, the PC?
|  | M5 Core2 | | # speakers


