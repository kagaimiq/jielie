# Zebronics ZEB-COUNTY 2 (HF-9100-65E-FM-V1 board)

A portable Bluetooth speaker. The board also carries an FM tuner, a USB-A host
port and a microSD slot for standalone playback (all present on the board; only
Bluetooth was exercised in detail).

- SoC: [AC6965E](../../chips/br25/index.md#ac6965e), marked `AC21BP0D079-65E4`
- Amplifier: LTK5128D
- Charger: single-cell Li-ion charger, SOT-23-5, marked `LTH7` (TP4056/LTC4054-type; mark not positively identified)
- Crystal: 24 MHz
- Board date: 2021-3-4
- Rated 3 W RMS, 5 V 1 A input

![SoC side](back.jpg)
![Button side](front.jpg)

## Bluetooth

Observed from a Linux host (BlueZ). The device name is `ZEB-COUNTY2`.

| Handle  | Service name | Service                             | Profile version |
|---------|--------------|-------------------------------------|-----------------|
| 0x10001 | JL_A2DP      | Audio Sink                          | A2DP 1.3        |
| 0x10002 |              | AV Remote / AV Remote Controller    | AVRCP 1.5       |
| 0x10003 | JL_HFP       | Handsfree (RFCOMM channel 4)        | HFP 1.5         |
| 0x10005 |              | AV Remote Target                    | AVRCP 1.5       |
| 0x10006 | JL_HID       | Human Interface Device ("hid key")  | HID 1.0         |
| 0x1000a |              | PnP Information                     |                 |

- PnP ID: `bluetooth:v05D6p000Ad0240`
- A2DP codec: SBC only, 16/32/44.1/48 kHz, bitpool 2-38
- AVRCP absolute volume commands are accepted
- HFP: `AT+BRSF=671`, `AT+BAC=1,2` (CVSD and mSBC)
- Battery level is reported with `AT+IPHONEACCEV`, after `AT+XAPL=ABCD-1234-0100,10`
