# IoT-Based Email Alert System using NodeMCU

## Overview
A Wi-Fi-enabled real-time environmental monitoring system built on the ESP8266 (NodeMCU). It continuously reads sensor data and automatically sends an email alert the moment a reading crosses an abnormal threshold — removing the need for manual, round-the-clock checking.

## Tools & Hardware Used
- NodeMCU (ESP8266)
- Environmental sensors (temperature/humidity/gas — update with the exact sensors you used)
- Arduino IDE
- SMTP/email API for alert delivery

## How It Works
The ESP8266 continuously polls the connected sensors. When a reading goes outside the normal range, it triggers an automated email alert pipeline, so monitoring can happen remotely without manual supervision.

## Results / Output
_Add a photo of your hardware setup and/or a screenshot of a sample alert email here._

## How to Run
1. Flash the code onto your NodeMCU using the Arduino IDE.
2. Update the Wi-Fi credentials and email settings in the code.
3. Connect the sensors as per the wiring diagram.
4. Power on the board — it will start monitoring and sending alerts automatically.
