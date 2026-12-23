# Smart Parking Lot (IoT)

**A Raspberry Pi parking lot system with live spot tracking and a desktop dashboard, connected over MQTT.**

A keypad on a Raspberry Pi marks parking spots as taken or free, and a DHT11 sensor reports temperature and humidity. A desktop app shows the lot in real time and can send commands back, like switching warning lights on and off.

## How it works

1. **Raspberry Pi side** (`subscribe.py`): scans a 4×4 keypad (keys 1–5 mark a spot taken, 6–0 free it, C clears the lot), reads the DHT11 sensor by decoding its raw signal on a GPIO pin, sends an update every 2 seconds, and drives red/green warning LEDs on command.
2. **MQTT messaging:** both sides talk through a public MQTT broker using publish/subscribe topics, so messages flow both ways.
3. **Dashboard** (`publish.py` + `pal_del3.ui`): a PyQt5 app that ticks parking spots as taken or free, shows temperature and humidity, and has buttons for warning lights (red/green LEDs) and a box for custom commands.

## Run it

```
pip install PyQt5 paho-mqtt        # on your computer
python publish.py                  # dashboard

pip install paho-mqtt RPi.GPIO smbus   # on the Raspberry Pi
python subscribe.py
```

## Tools

Python · Raspberry Pi (GPIO) · MQTT (paho-mqtt) · PyQt5 · DHT11 sensor

## Files

| File | What it does |
|---|---|
| `publish.py` | Desktop dashboard: shows spots and sensor data, sends commands |
| `subscribe.py` | Raspberry Pi side: keypad, DHT11 sensor, LEDs and messaging |
| `pal_del3.ui`, `pal_del3.py` | Dashboard layout (Qt Designer) |
| `test.qrc`, `test_rc.py` | Images and resources for the dashboard |
| `Parking_lot_system_Report.pdf` | Project report |
