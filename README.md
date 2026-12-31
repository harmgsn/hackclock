# HackClock

A Raspberry Pi RGB LED matrix clock that displays the current date, time, temperature, and humidity, with automatic nighttime dimming.

![HackClock Example](https://github.com/harmgsn/hackclock/blob/main/Example.png)

## Overview

This repository provides two implementations depending on your weather data source:

- **`tempest-weather-clock.py`** *(Recommended)* — Fetches live weather data from a WeatherFlow Tempest weather station.
- **`main.py`** — Alternative implementation using the OpenWeatherMap API (updated for Pillow 10+ compatibility).

## Hardware Requirements

- Raspberry Pi
- 64×32 RGB LED Matrix panel
- Adafruit RGB Matrix HAT or Bonnet (configured for `adafruit-hat-pwm` by default)

## Installation

1. Clone the repository (or download `tempest-weather-clock.py`, `04B_24__.TTF`, and `tempest-weather-clock-setup.sh`):

   ```bash
   git clone https://github.com/harmgsn/hackclock.git
   cd hackclock
   ```

2. Run the setup script to install system dependencies, create a Python virtual environment, install Python packages (`requests`, `pillow`), and set up the Adafruit RGB Matrix library:

   ```bash
   chmod +x tempest-weather-clock-setup.sh
   ./tempest-weather-clock-setup.sh
   ```

## Configuration

### Tempest Weather Clock (`tempest-weather-clock.py`)

Edit `tempest-weather-clock.py` and configure your Tempest **API Key** and **Station ID**.

### OpenWeatherMap Clock (`main.py`)

Edit `main.py` and update the following values:

- `OWM_ZIP` — Your ZIP code / location query for OpenWeatherMap.
- `OWM_API_KEY` — Your OpenWeatherMap API key.
- `DALLAS_GREEN` — Customize the display color as needed. Values are in `(R, G, B)` format; if your LED panel swaps blue and green channels (`RBG`), swap the second and third values accordingly.
- `options.hardware_mapping` — Adjust if you are not using `adafruit-hat-pwm`.

## Usage

Run the clock using the virtual environment's Python interpreter with `sudo` (required for GPIO access):

```bash
sudo ./env/bin/python3 tempest-weather-clock.py
```

Or, to run the OpenWeatherMap version:

```bash
sudo ./env/bin/python3 main.py
```

## Note

I am not a developer — this code works for me, but your mileage may vary. Feel free to fork or modify it to suit your own setup.

## License

This project is licensed under the [MIT License](LICENSE).
