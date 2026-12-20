Smart Sewer Gas Detector

Project Description

The Smart Sewer Gas Detector is an Arduino-based safety monitoring system designed to improve the safety of sewer workers. It uses an MQ-135 gas sensor to monitor air quality and detect changes in gas levels. The system displays real-time readings on an LCD and uses red and green LEDs to indicate unsafe and normal conditions. When the readings exceed the predefined threshold, a gas alert is displayed. This project aims to provide early warnings and reduce the risk of exposure to harmful gases in sewer environments.

Components Used

- Arduino UNO
- MQ-135 Gas Sensor
- 16×2 I2C LCD Display
- Red LED
- Green LED
- Connecting Wires
- Breadboard

Software Used

- Arduino IDE
- Embedded C / Arduino C++

Working Principle

The MQ-135 sensor reads the surrounding air quality and sends analog values to the Arduino. The Arduino compares the readings with a predefined threshold of 400. If the value reaches or exceeds the threshold, the red LED turns ON and the LCD displays "GAS ALERT!". Otherwise, the green LED turns ON and the LCD displays "Status: NORMAL".

Future Enhancements

- IoT-based real-time monitoring.
- Mobile application integration.
- Identification of highly affected areas.
- Area-wise gas monitoring and alerts.

Objective

To develop a simple and cost-effective monitoring system that provides early warnings about unsafe air conditions and helps improve sewer worker safety.# Smart-sewer-gas-detector-
The smart sewer gas detector is a safety monitering system that uses an MQ-135 sensor and Arduino to detect harmful gas changes in sewer environments.It provides alerts through red and green LED's, and LCD display when unsafe conditions are detected.The main aim is to protect sewer workers by providing early warnings and improving workplace safety.
