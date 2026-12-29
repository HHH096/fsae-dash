# FSAE Dash — Open-Source Formula SAE Dashboard

An open hardware + firmware dashboard for Formula SAE / Formula Student
electric race cars, built around the ESP32-S3.

## Why

Student teams need a dashboard that survives a 9–30 V vehicle bus, logs
telemetry, talks CAN to the VCU/BMS, and can be hand-soldered in a dorm
room. Commercial dashes are expensive and closed; this project is a
modular, copy-from-proven-references design that any team can adapt.

## Architecture (9 modules)

| Module | Implementation |
|---|---|
| Power & protection | 9–30 V input, SMBJ33A TVS, TPS54360 buck to 5 V, AMS1117-3.3 |
| Main controller | ESP32-S3-WROOM-1 |
| CAN bus | TWAI + TJA1051T/3, split termination, silent-on-boot |
| Display | DWIN DMG80480T043_09WN 4.3" IPS serial HMI (800×480) |
| Storage | microSD (TF) side-insert, SPI |
| 4G telemetry | Air780E core-board adapter with level shifting |
| Positioning | LC29H-BA GNSS, external antenna |
| IMU | QMI8658A 6-axis |
| Debug | USB-C, boot/reset buttons, UART header |

## Status

- Schematic: 9 pages, 155 component positions, official DRC
  0 fatal / 0 error, netlist verified pin-by-pin.
- PCB layout: double-sided placement in progress (heating-plate parts
  on top, hand-solder-only parts on bottom), 4-layer, hand-solder
  friendly 0805 passives.
- Firmware: ESP32-S3 Arduino/ESP-IDF, CAN telemetry + display driver
  (being cleaned up for release).

## Design rules

- 0805 passives, hand-solder first; LGA parts grouped on one side for
  a 50×50 mm heating plate.
- Wide-input power stage first (never hang an LDO/MP2307 on 30 V).
- Antenna keep-outs at board edge; TF card slot channel unobstructed.
- Every module copied from a proven open-source or vendor reference,
  only interfaces adapted.

## License

MIT for firmware/docs; CERN-OHL-P for hardware (to be confirmed
before first release tag).
