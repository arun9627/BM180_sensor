BMP180 Sensor Monitoring System

Introduction

This project uses a BMP180 sensor to measure:

- Temperature (°C)
- Pressure (hPa)
- Altitude (m)

The sensor data is sent using MQTT, stored in a MySQL database, and SMS alerts are sent using Twilio when the temperature exceeds the set limit.


Components Used

- BMP180 Sensor
- ESP8266/ESP32/Arduino
- MQTT Broker (EMQX)
- Python
- MySQL Database
- Twilio SMS Service



Working

1. BMP180 reads temperature, pressure, and altitude.
2. Data is published to MQTT topics.
3. Python receiver subscribes to the topics.
4. Sensor data is stored in a MySQL database.
5. If temperature is above 30°C, an SMS alert is sent.



MQTT Topics

Topic| Data
sensor/bmp180/temp| Temperature
sensor/bmp180/pres| Pressure
sensor/bmp180/alt| Altitude



Database Table

CREATE TABLE bmp180_data (
    id INT AUTO_INCREMENT PRIMARY KEY,
    temperature FLOAT,
    pressure FLOAT,
    altitude FLOAT,
    timestamp DATETIME
);



Required Python Libraries

pip install paho-mqtt
pip install mysql-connector-python
pip install twilio


Sample Output

Temperature: 29.5 °C
Pressure: 1012.3 hPa
Altitude: 25.4 m



Features

- Real-time monitoring
- MQTT communication
- MySQL data storage
- SMS alerts using Twilio
- Easy to expand for IoT applications



Conclusion

This project demonstrates an IoT-based environmental monitoring system using a BMP180 sensor, MQTT communication, MySQL database storage, and Twilio SMS notifications.
