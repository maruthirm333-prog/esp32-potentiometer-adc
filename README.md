# ESP32 Potentiometer ADC Reader

Reads analog voltage from a potentiometer and prints values over Serial.

## How it works
Reads the ADC value (0–4095) from GPIO 34 every 200ms and prints it to Serial Monitor at 115200 baud.

## Components
- ESP32 Dev Board
- 10kΩ potentiometer

## Wiring
| Component | ESP32 Pin |
|-----------|-----------|
| Pot wiper | GPIO 34   |
| Pot ends  | 3.3V, GND |

## Part of
[EC Simplified](https://www.youtube.com/@ECSimplifiedKannada) — ESP32 beginner series

