# IoT-Based Smart Bus Tracking Using KiwisIoT

## Introduction

Public transportation plays an important role in everyday life. Passengers and transport operators need reliable information about vehicle locations to improve travel planning, fleet visibility, and transportation management.

In this project, I demonstrate an IoT-Based Smart Bus Tracking System using the NodeMCU ESP8266, GPS technology, and the KiwisIoT platform. The system collects geographical location information from a bus and transmits it to a cloud dashboard through an internet connection.

Using KiwisIoT, users can remotely monitor bus location data and observe the latest available tracking information.

## Project Overview

The Smart Bus Tracking System is designed to collect the geographical coordinates of a bus and send them to the KiwisIoT cloud platform.

A GPS receiver obtains the bus's latitude and longitude. The ESP8266 processes the GPS information and transmits it through a Wi-Fi connection.

The KiwisIoT dashboard displays the received tracking information, allowing transport operators to observe the bus's reported location remotely.

This system provides a foundation for connected public transportation monitoring and can be extended with route information, speed monitoring, and fleet management features.

## Hardware Components

- NodeMCU ESP8266
- GPS module, such as NEO-6M, if used
- GPS antenna, if required by the selected module
- Jumper wires
- USB cable and suitable power supply
- Breadboard or suitable mounting arrangement

## Software Requirements

- Arduino IDE
- ESP8266 Board Package
- TinyGPS++ Library, if using a compatible GPS module
- KiwisIoT Arduino Library
- KiwisIoT Dashboard

## Circuit Connections

The GPS module communicates with the ESP8266 through a serial connection.

For a typical NEO-6M GPS module, the following example connections can be used:

| GPS Module | NodeMCU ESP8266                    |
| ---------- | ---------------------------------- |
| TX         | D5 (GPIO14), example               |
| RX         | D6 (GPIO12), example               |
| GND        | GND                                |
| VCC        | According to module specifications |

The GPS module's TX pin connects to the ESP8266's selected software serial RX pin. The GPS module's RX pin connects to the selected software serial TX pin.

These are example connections, not confirmed project pin assignments. Check the GPS module's voltage requirements before connecting it. Ensure that signals connected to ESP8266 GPIO pins do not exceed 3.3V.

For installation inside a bus, use a stable power supply and secure mounting. The GPS antenna should be positioned where it can receive satellite signals effectively.

## Arduino Programming

The Arduino program receives GPS information from the connected GPS module and extracts the bus's geographical coordinates.

The TinyGPS++ library can decode GPS information such as latitude, longitude, speed, and location validity.

The ESP8266 connects to a Wi-Fi network and sends the processed tracking information to the KiwisIoT cloud platform.

### Required Libraries

- ESP8266WiFi – Provides wireless network connectivity.
- TinyGPS++ – Parses GPS data from compatible GPS receivers.
- SoftwareSerial – Provides an additional serial interface when required.
- KiwisIoT – Supports communication with the KiwisIoT platform.

### Configuration

Update your Wi-Fi credentials and KiwisIoT Topic ID in the Arduino program.

```cpp
const char* ssid = "YOUR_WIFI_NAME";
const char* pass = "YOUR_WIFI_PASSWORD";
const char* topic = "YOUR_TOPIC_ID";
```

The GPS serial configuration, coordinate extraction, data validation, and KiwisIoT transmission functions must match the actual GPS module and installed library version.

The program should transmit coordinates only when the GPS receiver has obtained a valid location fix.

## KiwisIoT Dashboard Setup

I use KiwisIoT to visualize the bus location information collected by the GPS receiver and transmitted through the ESP8266.

After creating a dashboard or topic, configure the corresponding Topic ID in the Arduino program. Once the controller connects to Wi-Fi, the GPS tracking information can be transmitted to the cloud dashboard.

### Dashboard Configuration

The following is a suggested dashboard structure. Actual channels must match the Arduino implementation.

| Channel | Parameter     | Unit / Data Type | Recommended Widget |
| ------- | ------------- | ---------------- | ------------------ |
| 0       | Bus Latitude  | Decimal Degrees  | Numeric Display    |
| 1       | Bus Longitude | Decimal Degrees  | Numeric Display    |
| 2       | Bus Speed     | km/h             | Gauge              |
| 3       | GPS Status    | Text             | Status Indicator   |

Latitude and longitude can be used together to identify the bus's reported geographical position. If a map widget is available in the dashboard or application, these coordinates can be used to display the bus on an interactive map.

For a fleet management implementation, each bus should have a unique device identifier or topic so that its tracking information can be monitored separately.

## Working Principle

When the system is powered on, the ESP8266 initializes the GPS communication interface and connects to the configured Wi-Fi network.

The GPS receiver communicates with satellites and obtains the geographical position of the bus. Once a valid GPS fix is available, it provides latitude and longitude coordinates.

The ESP8266 receives the GPS data and processes it using the GPS parsing library. The controller can also extract additional information, such as speed, when supported by the receiver.

The processed tracking information is transmitted to the KiwisIoT cloud platform through Wi-Fi.

The KiwisIoT dashboard displays the received coordinates and other configured parameters. Transport operators can use this information to observe the bus's latest reported location.

This process repeats at the configured update interval while GPS and network connectivity are available.

## Testing and Results

The system can be evaluated using the following checks:

- Verify that the GPS module powers on correctly.
- Check GPS communication through the Arduino Serial Monitor.
- Test the system in an outdoor location with a suitable view of the sky.
- Confirm that the GPS receiver obtains a valid location fix.
- Verify that latitude and longitude values are reasonable.
- Confirm that the ESP8266 connects to Wi-Fi.
- Verify that tracking data reaches the KiwisIoT dashboard.
- Compare the displayed coordinates with a trusted map service.
- Move the device to different locations and check whether the coordinates update.
- Test the system when GPS or network connectivity is temporarily unavailable.

Actual location accuracy, update frequency, and network performance should be documented after testing the assembled hardware.

## Applications

- Public bus location monitoring
- School and college bus tracking
- Private transport fleet monitoring
- Employee transportation management
- Passenger transport services
- GPS-based vehicle tracking
- Smart city transportation projects

## Advantages

- Provides remote visibility of bus location information.
- Uses GPS technology to obtain geographical coordinates.
- Enables cloud-based tracking through KiwisIoT.
- Supports centralized monitoring of multiple buses.
- Can be expanded with route and speed information.
- Provides a foundation for smart transportation applications.

## Limitations and Safety Considerations

- GPS accuracy depends on satellite visibility and environmental conditions.
- Wi-Fi connectivity is required for the described cloud transmission method.
- Network interruptions may delay location updates.
- GPS data may be unavailable indoors or in areas with poor satellite reception.
- The dashboard should indicate when location information is stale or invalid.
- Vehicle location data should be shared only with authorized users.
- A Wi-Fi-only prototype may not provide continuous tracking across an entire bus route. A cellular communication module can be considered for wider-area coverage.
- This educational prototype should not replace certified fleet tracking or transportation safety systems.

## Future Improvements

- Integrate a GSM or cellular communication module for tracking beyond Wi-Fi coverage.
- Display bus locations on an interactive map.
- Add route history and journey tracking.
- Include real-time speed monitoring.
- Add GPS signal and network status indicators.
- Support multiple buses through a centralized fleet dashboard.
- Integrate estimated arrival time calculations.
- Add geofencing for route and stop monitoring.
- Develop a passenger-facing mobile application.
- Store historical location data for transportation analysis.
- Add alerts when a bus deviates from its planned route.

## Conclusion

The IoT-Based Smart Bus Tracking System demonstrates how GPS and IoT technologies can improve vehicle location visibility and transportation monitoring.

By combining the GPS receiver, ESP8266 NodeMCU, and KiwisIoT cloud dashboard, the project provides an educational foundation for developing connected bus tracking and fleet management applications.

With additional communication technologies, mapping features, and route analysis, the system can be extended into a more comprehensive smart transportation solution.

## Explore KiwisIoT

I use KiwisIoT to connect IoT hardware with a cloud-based dashboard, making it easier to monitor sensor data and connected devices remotely.

If you are interested in developing your own IoT applications, explore the KiwisIoT platform and its example projects. You can also explore the Arduino library and integration resources to learn how to connect your hardware, transmit sensor data, and build connected monitoring applications.

**Website:** https://www.kiwisiot.in/

**Example Projects:** https://github.com/Kiwistron/KiwisIoT-Projects/tree/main

**GitHub Repository:** https://github.com/Kiwistron/KiwisIoT-Projects

## Author

**Hariprasath S**

GitHub: https://github.com/harispidy07

---
