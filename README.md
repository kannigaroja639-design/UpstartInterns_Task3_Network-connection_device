Upstartinterns – Task 03:  Network-Connected Device

Project Title

IoT-Based Temperature and Humidity Monitoring System Using ESP32 and DHT22

1. Introduction

This project is designed to monitor temperature and humidity using an ESP32 microcontroller and DHT22 sensor.

The collected sensor readings are transmitted to an MQTT broker through Wi-Fi. The system also includes offline data buffering and automatic reconnection to handle unreliable network connections.

2. Objectives

- To measure temperature and humidity using the DHT22 sensor.
- To transmit sensor readings through Wi-Fi using MQTT.
- To implement automatic Wi-Fi and MQTT reconnection.
- To store readings temporarily when the network is unavailable.
- To transmit buffered readings after reconnection.

3. Components Required

S.No| Component| Quantity
1| ESP32 Development Board| 1
2| DHT22 Sensor| 1
3| Jumper Wires| As required
4| Wokwi Simulator| 1

4. Hardware Connections

DHT22 Pin| ESP32 Pin
VCC| 3.3V
DATA| GPIO 4
NC| Not Connected
GND| GND

5. Software and Technologies

- Arduino IDE compatible C++ code
- Wokwi Online Simulator
- ESP32 Microcontroller
- DHT22 Sensor Library
- PubSubClient MQTT Library
- Wi-Fi Communication
- MQTT Protocol

6. Working Principle

1. The DHT22 sensor measures temperature and humidity.
2. The ESP32 reads the sensor values.
3. The readings are converted into JSON format.
4. The ESP32 connects to Wi-Fi and an MQTT broker.
5. Sensor data is published to the MQTT topic.
6. If the MQTT connection is unavailable, readings are stored in an offline buffer.
7. When the connection is restored, the stored readings are transmitted automatically.

7. Key Features

A. MQTT Data Publishing

Sensor readings are published to an MQTT broker using Wi-Fi.

B. Automatic Reconnection

The ESP32 periodically attempts to reconnect when Wi-Fi or MQTT connectivity is lost.

C. Offline Data Buffering

When MQTT is unavailable, sensor readings are temporarily stored in ESP32 RAM.

D. Automatic Data Transmission

After MQTT reconnection, buffered readings are transmitted before new live readings.

8. MQTT Configuration

- MQTT Broker: broker.hivemq.com
- Port: 1883
- Protocol: MQTT
- Topic: task03/iot-monitor/student01/readings

The project uses a public MQTT broker for demonstration purposes.

9. Expected Output

Example sensor readings:

{
  "reading_no": 1,
  "temperature_c": 24.0,
  "humidity_percent": 40.0,
  "time_ms": 5007
}

Serial Monitor messages:

ESP32 DHT22 IoT PROJECT STARTED!

Connecting to WiFi...
MQTT Connected!

Buffered reading sent!

Data published successfully!

10. Testing and Results

Test| Expected Result
Sensor reading| Temperature and humidity displayed
Wi-Fi connection| ESP32 connects successfully
MQTT publishing| Data sent to MQTT broker
Offline condition| Readings stored in buffer
Reconnection| MQTT connection restored
Buffered transmission| Stored readings sent to broker

The initial simulation confirmed sensor readings, MQTT connection, offline buffering and buffered data transmission.

The full network-loss and reconnection test should also be performed and documented separately.

11. Limitations

- Offline readings are stored in RAM and are lost if the ESP32 restarts.
- The public MQTT broker may occasionally be unavailable.
- The demonstration uses unencrypted MQTT communication.
- The project is simulated using Wokwi rather than tested on physical hardware.

12. Conclusion

The project demonstrates an IoT-based temperature and humidity monitoring system using ESP32 and DHT22. It successfully demonstrates MQTT communication, offline data buffering and buffered data transmission, providing a basic solution for handling unreliable network connectivity.
