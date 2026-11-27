# EasySunSystem

*[Version française](README.fr.md)*

Monitoring of an EasySunSystem solar power plant through a web interface running on a Raspberry Pi.

The system reads the inverter data over Modbus (RS485), stores it in SQLite, and serves a web interface that any browser can open.

![Production](assets/img/production.png)
![Consumption](assets/img/consumtion.png)
![Interface](assets/img/main.png)

---

## Quick start (no hardware)

Simulation mode lets you try the application without being connected to a power plant:

```bash
# Install the dependencies
pip install -r requirements.txt

# Start in simulation mode
python app.py --simulate -p 5000
```

Open http://localhost:5000 in your browser. Three days of simulated data are generated at start-up (realistic solar curve, varying consumption, battery charge and discharge).

Options:
```bash
python app.py --simulate -p 5000     # Simulation mode, port 5000 (local development)
python app.py --simulate             # Simulation mode, port 80 (needs sudo)
python app.py                        # Real mode (Raspberry Pi, Modbus connection)
```

---

## Installation on a Raspberry Pi

### Hardware

- Raspberry Pi 3B+ or newer (built-in Wi-Fi)
- USB to RS485 adapter
- RS485 cable to the inverter
- Raspberry Pi power supply
- microSD card (8 GB minimum)

### Step 1: prepare the SD card

1. Download [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
2. Flash **Raspberry Pi OS Lite (64-bit)** to the SD card
3. In the imager's advanced settings, enable SSH and set a password

### Step 2: install the project

Connect the Pi with Ethernet (or over SSH on the local network), then:

```bash
# Clone the project
git clone https://github.com/Theodemo/easy_sun_system.git
cd easy_sun_system

# Run the automatic installation
sudo bash setup_rpi.sh
```

The `setup_rpi.sh` script does everything:
- Updates the system
- Installs hostapd, dnsmasq and the Python dependencies
- Sets up the Wi-Fi hotspot (SSID: **EasySunSystem**)
- Sets up the captive portal (automatic redirection)
- Enables the systemd services so the application starts at boot
- Reboots the Pi

### Step 3: wiring

1. Plug the USB-RS485 adapter into the Raspberry Pi
2. Connect the RS485 cable between the adapter and the inverter's Modbus port
3. Power the Raspberry Pi

The system starts on its own.

---

## First connection

### 1. Join the power plant's Wi-Fi

From a phone or a computer:

| | |
|---|---|
| **Wi-Fi network** | `EasySunSystem` |
| **Password** | `easysunsystem` |

### 2. Open the interface

A **"Sign in to network"** pop-up appears on the phone. It opens the monitoring interface directly.

If the pop-up does not appear, open any website in the browser (for example google.com): you are redirected automatically.

As a last resort, go to `http://192.168.0.254`.

### 3. Connect to your home router (optional)

To reach the interface from your home network:

1. Open the **Settings** tab
2. Enter the name and password of your router's Wi-Fi
3. Click **Configure**
4. The Raspberry Pi joins your router at the next reboot
5. Its IP address on your network is shown on the Settings page

---

## Web interface

### Live view

Shows the live data from the power plant:
- Solar panel voltage (V)
- Solar power (W)
- Battery voltage and charge (V / %)
- Power consumed (W)

The data refreshes every 30 seconds.

### History

Production and consumption charts over a chosen period:
- Date picker (start / end)
- Zoom and navigation in the charts
- Total energy produced and consumed in kWh

Data is recorded every 3 minutes and kept for 1 year.

### Settings

- Wi-Fi configuration of the home router
- System date and time update
- Deletion of the historical data

---

## Project architecture

```
easy_sun_system/
  app.py                    # Entry point (--simulate for simulation mode)
  config.py                 # Central configuration
  setup_rpi.sh              # Raspberry Pi installation script
  requirements.txt          # Python dependencies
  easysun/
    __init__.py             # Flask app factory
    routes/
      pages.py              # HTML pages (dashboard, history, settings)
      api.py                # JSON API (live data, charts)
      system.py             # System API (Wi-Fi, time, data)
    services/
      reader.py             # Abstract interface (real / simulation)
      modbus_service.py     # Modbus RS485 communication
      simulator.py          # Realistic solar simulation
    database/
      db.py                 # SQLite connection handling
      repository.py         # Storage, queries, energy computation
    models/
      registers.py          # Modbus register map
    utils/
      validation.py         # User input validation
      network.py            # Wi-Fi configuration, IP detection
    tasks/
      scheduler.py          # Background tasks (saving, clean-up)
  templates/                # Jinja2 HTML templates
  static/
    css/main.css            # Styles (dark theme, responsive)
    js/                     # JavaScript (vanilla, no jQuery)
    vendor/                 # Chart.js
  config/                   # Raspberry Pi configuration files
  tests/                    # Unit tests (pytest)
```

The SQLite database (`data.db`) is created automatically on first start.

---

## Development

### Run the tests

```bash
python -m pytest tests/ -v
```

### Environment variables

| Variable | Description | Default |
|----------|-------------|--------|
| `EASYSUN_SIMULATION` | Simulation mode (`true`/`false`) | `false` |
| `EASYSUN_MODBUS_PORT` | Modbus serial port | `/dev/ttyUSB0` |
| `EASYSUN_SLAVE_ADDR` | Modbus slave address | `4` |
| `EASYSUN_BAUDRATE` | Modbus baud rate | `19200` |
| `EASYSUN_PORT` | Web server port | `80` |
| `EASYSUN_SAVE_INTERVAL` | Save interval (seconds) | `180` |
| `EASYSUN_RETENTION_DAYS` | Data retention (days) | `365` |

### Useful systemd commands

```bash
sudo systemctl status easy_sun.service      # Application status
sudo systemctl restart easy_sun.service     # Restart the application
sudo systemctl stop easy_sun.service        # Stop the application
journalctl -u easy_sun.service -f           # Follow the logs
```

---

## Contact

Author: **Théo de Morais**
Created: August 2023
