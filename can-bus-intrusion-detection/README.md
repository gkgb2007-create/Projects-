# CAN Bus Intrusion Detection System

This project keeps watch over a car's internal communication network (CAN bus) and flags any suspicious or unauthorized messages in real time — basically like an antivirus, but for a vehicle's internal systems.

## Why I built this

Modern cars have a lot of electronic parts (engine control, brakes, infotainment, etc.) that all talk to each other over the CAN bus. The problem is this network wasn't built with security in mind, so it's fairly easy to send fake or harmful messages if someone gets access. I wanted to build something that could catch this kind of tampering as it happens.

## What it does

- Reads and analyzes CAN bus traffic in real time
- Flags messages that look unauthorized, spoofed, or abnormal
- Detects 92% of intrusions in testing
- Processes each message frame in under 3 milliseconds

## Components used

- ESP32
- MCP2515 CAN transceiver module
- Python (for logging and testing)
- CAN bus/OBD-II simulator (for safe testing without a real vehicle)

## How it works

The MCP2515 module connects to the CAN bus and talks to the ESP32 over SPI, picking up every message (ID, data, timing) that passes through. The ESP32 keeps a baseline of what "normal" traffic looks like — which IDs should appear, how often, and what kind of data they usually carry. Every new message gets checked against this baseline:

- Is the message ID something that shouldn't be there?
- Is it showing up way more often than it should (which could mean flooding or replay attacks)?
- Does the data look off compared to what's expected?

If something doesn't match, it gets flagged and logged, and I used a Python script to simulate different types of attacks to test how well the system caught them.

## Results

- Caught 92% of simulated intrusions
- Processed each frame in under 3ms, which is fast enough for real-time use in a vehicle
- Tested against spoofing, message flooding, and malformed data attacks

## Tools used

ESP32, MCP2515 CAN transceiver, SPI, CAN protocol, Python, Embedded C

## What I'd improve next

- Try a lightweight machine learning model for smarter anomaly detection
- Add automatic responses, like isolating a compromised device on the network
- Build a live dashboard to visualize alerts
- Test on a real vehicle's CAN network (under proper authorization)

## How to set it up

1. Connect the MCP2515 module to the ESP32 over SPI
2. Wire the MCP2515's CAN-H/CAN-L lines to the CAN bus or simulator
3. Upload the firmware to the ESP32
4. Run the Python script to view flagged messages and logs in real time

## Author

Gurubaran G K — B.E. Electronics & Communication Engineering, Sri Eshwar College of Engineering
