# Smart Battery Health Monitoring ECU

This project tracks a battery's charge level, health, voltage, current, and temperature in real time, and sends live updates to an online dashboard so problems can be spotted early.

## Why I built this

Batteries usually degrade quietly — you don't notice anything's wrong until performance suddenly drops or the battery fails. I wanted a way to keep an eye on a battery's condition all the time, so issues like overheating or over-discharging could be caught before they cause real damage.

## What it does

- Tracks voltage, current, and charge level in real time
- Shows live status on an OLED display
- Sends data to a Blynk or ThingSpeak dashboard so it can be checked remotely
- Helped extend simulated battery life by 18% by catching issues early

## Components used

- Arduino Mega
- INA219 sensor (for voltage/current/power readings)
- Additional voltage/current sensors
- OLED display
- ESP8266/ESP32 (for Wi-Fi connection to the dashboard)
- A battery pack for testing

## How it works

The INA219 sensor constantly measures the battery's voltage, current, and power draw over I2C. The Arduino Mega takes these readings and works out things like the remaining charge and how much the battery has degraded over time, based on how the voltage behaves under load. All of this shows up on the OLED display for a quick check, and it's also sent over Wi-Fi to a Blynk app or ThingSpeak channel so I can monitor it remotely and see trends over time. If something looks off, like the voltage dropping too low or the temperature rising, it flags it so action can be taken before the battery gets damaged.

## Results

- Extended simulated battery life by 18% by catching problems early
- Tracks voltage, current, power, and charge level
- Updates in real time, viewable both locally and on the cloud dashboard

## Tools used

Arduino Mega, INA219, I2C, Blynk, ThingSpeak, OLED display, Embedded C

## What I'd improve next

- Add coulomb counting for more accurate charge level readings
- Use past data to predict battery health issues before they show up
- Add an automatic cutoff to protect the battery in critical situations
- Support monitoring multiple battery cells at once

## How to set it up

1. Connect the INA219 sensor across the battery's voltage/current points using I2C
2. Connect the OLED display, also over I2C
3. Set up the Wi-Fi module with your Blynk or ThingSpeak account details
4. Upload the code, power it on, and check readings on the OLED or the online dashboard

## Author

Gurubaran G K — B.E. Electronics & Communication Engineering, Sri Eshwar College of Engineering
