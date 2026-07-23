# ESP32 Temperature & Humidity Monitor (DHT22 + I2C LCD)

A real-time environmental monitoring system built on the ESP32, using a DHT22 sensor to measure temperature and humidity, with live readings displayed on a 16x2 I2C LCD. Developed as part of my IoT Internship at Decode Labs.

🔗 **Live Simulation:** [Wokwi Project](https://wokwi.com/projects/469719301229467649)

## Overview

This project demonstrates a non-blocking sensor polling architecture on the ESP32, avoiding `delay()` in favor of `millis()`-based timing. This keeps the main loop free for other tasks (networking, additional sensors, etc.) while still respecting the DHT22's minimum 2-second sampling interval.

## Hardware Used

| Component        | Details                          |
|-------------------|-----------------------------------|
| ESP32 Dev Board   | Main microcontroller             |
| DHT22 Sensor      | Temperature & humidity, connected to GPIO 4 |
| 16x2 I2C LCD      | Display, I2C address `0x27`      |

## Features

- **Non-blocking sampling** — uses `millis()` timing instead of `delay()`, keeping the loop responsive
- **Dual output** — readings printed to Serial Monitor (115200 baud) and displayed on LCD simultaneously
- **Error handling** — detects failed sensor reads (`isnan()` check) and displays "Sensor Error / Check wiring" on the LCD instead of invalid data
- **Clean LCD formatting** — fixed-width padding to prevent leftover characters from previous readings

## Circuit Connections

- DHT22 data pin → ESP32 GPIO 4
- I2C LCD → ESP32 SDA/SCL pins (I2C bus)
- Full wiring diagram available in `diagram.json` (view directly in Wokwi)

## Libraries Required

Listed in `libraries.txt`:
- `DHT sensor library`
- `LiquidCrystal_I2C`
- `Wire` (built-in)

## How to Run

**Option 1 — Simulate on Wokwi:**
1. Open the [Wokwi project link](https://wokwi.com/projects/469719301229467649)
2. Click the green ▶️ Play button to start the simulation

**Option 2 — Run on real hardware:**
1. Wire the components as shown in `diagram.json`
2. Install the required libraries via Arduino IDE Library Manager
3. Upload `sketch.ino` to your ESP32
4. Open Serial Monitor at 115200 baud to view readings

## Files

- `sketch.ino` — main firmware code
- `diagram.json` — circuit diagram (Wokwi format)
- `libraries.txt` — required library dependencies

## Author

Abdullah — Computer Systems Engineering graduate, IoT Intern at Decode Labs
