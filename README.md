# Polar PC Heart Rate Monitor

A lightweight, cross-platform Python script to continuously stream real-time heart rate data directly from Polar Heart Rate monitors (like the Polar H10, Verity Sense, OH1, etc.) to your PC via standard Bluetooth Low Energy (BLE).

Unlike the official SDK which only supports iOS and Android, this tool allows you to connect and capture biometrics on Windows, macOS, or Linux computers without needing any official Polar apps.

## Features
- **Plug-and-play**: Uses standard BLE profiles (no proprietary protocol reverse-engineering required for HR).
- **Auto-Discovery**: Automatically scans for and identifies nearby Polar devices.
- **Continuous Logging**: Non-stop data streaming directly to your terminal.

## Prerequisites

- **Python 3.7+**
- A computer with built-in Bluetooth (or a USB Bluetooth dongle)
- A Polar Heart Rate Monitor

## Installation

1. Clone or download this repository.
2. Install the required Python Bluetooth library (`bleak`):

```bash
pip install bleak
```

## How to Use

1. **Put on your Polar device**: Ensure the chest strap electrodes are wet so it detects a heartbeat. (The device will *not* transmit data unless it successfully detects your pulse).
2. Ensure your PC's Bluetooth is turned **ON**.
3. **Important for Windows Users**: Do NOT pair the device via Windows Bluetooth Settings first. If Windows pops up a "Tap to set up" notification, ignore it. If a "Pair Device? Allow/Cancel" block pops up *during* the script execution, click **Allow**.
4. Run the script:

```bash
python -u continuous_hr_monitor.py
```

## Example Output
```text
🔍 Scanning for Bluetooth devices for 10 seconds...

--- Discovered Devices ---
✅ Found Polar device: Polar H10 01B1DD30 [MAC: 24:AC:AC:01:B1:DD]
--------------------------

🔄 Connecting...
✅ Connected!
📥 Subscribing to continuous Heart Rate data... (Press Ctrl+C to stop)
💓 Heart Rate: 72 bpm
💓 Heart Rate: 73 bpm
💓 Heart Rate: 74 bpm
...
```

## License
MIT License
