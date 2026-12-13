-Wi-Fi Based Distance Monitoring System-

About the Project :

This project is built using ESP32 and an HC-SR04 ultrasonic sensor. It measures the distance of an object and sends the readings to ThingSpeak using Wi-Fi.

One of the main this i focused was handling Wi-Fi disconnections. Instead of losing readings when the connection is unavailable, the ESP32 stores them temporarily and uploads them once the connection is restored .

Components Used :

ESP32 DevKit

HC-SR04 Ultrasonic Sensor

Jumper wires .

Software and Platforms :

Arduino C++

Wokwi Simulator

ThingSpeak .


Connections :

VCC → VIN

GND → GND

TRIG → GPIO 5

ECHO → GPIO 18 .



Working :

The ultrasonic sensor measures the distance and sends the reading to the ESP32.

The ESP32 connects to Wi-Fi and uploads the measured values to ThingSpeak, where they can be viewed on a graph.

If Wi-Fi gets disconnected, the ESP32 automatically attempts to reconnect. Meanwhile, the readings are stored in a temporary buffer that can hold up to 10 values.  

Once Wi-Fi is connected again, the stored readings are uploaded to ThingSpeak .


How to Run :

Open the project in Wokwi.

Connect the HC-SR04 sensor according to the connections mentioned above.

Create a ThingSpeak channel and enable Field 1.

Add your ThingSpeak Write API Key in the code.

Start the simulation and check the Serial Monitor.

Open ThingSpeak to view the uploaded readings .


Testing :

I tested the project using Wokwi.

Checked distance measurement.

Verified data uploads to ThingSpeak.

Tested Wi-Fi disconnection and automatic reconnection.

Checked whether readings were stored during disconnection.

Verified that buffered readings were uploaded after reconnection .

Note :

The offline buffer uses ESP32 RAM and can store up to 10 readings. The stored readings are lost if the ESP32 restarts .

Project Evidence :

Screenshots of the circuit, sensor readings, ThingSpeak graph, Wi-Fi reconnection and offline buffering tests are included in this repository.

A demonstration video is also included .

Author :

Krithik

Project Evidence :

Screenshots and testing results are available in the [evidence folder](evidence/).

The project demonstration video is also linked in the evidence folder.
