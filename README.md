# Resideo/Honeywell Water Heater Accessory Support

This repo is intended to document and support the accessory port of various
similar modules of water heater controllers. Its currently known to work with
the Resideo WV8840C but should also work with similar Resideo and Honeywell
models.

Support includes documenting the protocol in [PROTOCOL.md](PROTOCOL.md) and
a ESPHome implementation.

## Minimal build: ESP32-C3 SuperMini

The valve's accessory port can be driven by a bare ESP32-C3 SuperMini with
three jumper wires and no extra parts, since the level handling is already on
the valve board:

| SuperMini | WV8840C COM port |
| --------- | ---------------- |
| GPIO4 (TX) | pin 1 (RX) |
| GPIO5 (RX) | pin 2 (TX) |
| GND | pin 3 (GND) |

Use [examples/water-heater-c3-supermini.yaml](examples/water-heater-c3-supermini.yaml).
It moves the unused placeholder TX from GPIO9 to GPIO10, because GPIO9 is the
C3's BOOT strapping pin and is wired to the BOOT button on the SuperMini.
