# Air Quality Monitor V1

My first indoor air quality monitor: an Adafruit ESP32-S2 Feather running CircuitPython, with three I2C sensors. It publishes readings as JSON over MQTT. I used Node-RED, InfluxDB and Grafana to store and chart them.

Full write-up: [dskelley.com/aqm-v1.html](https://www.dskelley.com/aqm-v1.html)

This version has been replaced by [V2](https://github.com/dillon-kelley/Air-Quality-Monitor-2---SEN55) and [V3](https://github.com/dillon-kelley/Air-Quality-Monitor-3---SEN66), which are simpler to build.

## Parts
- Adafruit ESP32-S2 Feather
- PMSA003I: particulates
- SGP30: VOCs and estimated CO2
- BME680: temperature, humidity and pressure
- STEMMA QT cables

## Files
- `CIRCUITPY/AirQualityMonitor.py`: the main program
- `CIRCUITPY/lib/`: some of the libraries it needs
- `SGP30 Calibration/`: finds the SGP30 baseline values
- The other files are sensor, sleep and battery tests.

## Setup
1. Copy `AirQualityMonitor.py` to the board as `code.py`, along with `lib/`. Get any missing libraries, such as `adafruit_bme680` and `adafruit_lc709203f`, from the [Adafruit CircuitPython bundle](https://circuitpython.org/libraries).
2. Add a `secrets.py` with a `secrets` dictionary containing `ssid`, `password`, `broker` and `port`.
3. Replace the SGP30 baseline and the temperature offset with values for your own sensors.
