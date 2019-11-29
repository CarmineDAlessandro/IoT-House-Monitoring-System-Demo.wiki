This project was made for the class of Laboratory of IoT. The official material of the class was the Arduino Uno Wifi Rev2 board and other sensors and actuators. The project is made by 2 main parts: the board and the cloud. In this document there will be first a description of the functionalities offered by the system to the end user, then a practical guide about the implementation of the project.

# How the system works
The board has 3 sensors monitoring 4 environmental parameters (humidity, temperature, light, gas), 3 actuators (display, 2 LEDs) and 1 button. The system automatically collects the data from the environment and displays it while the 2 LEDs are turned on or off.
### Wait mode - The user is at home
If the red LED is turned on while the green one is turned off, the system is in wait mode. In this mode it is not sending data to the cloud because the user is at home, so there is no need for monitoring. To activate the monitoring mode press the button.
### Monitoring mode - The user is away
If the green LED is turned on while the red one is turned off, the system is in monitoring mode. In this mode it is actively sending data to the cloud because the user is not at home, so there is actual need for environment monitoring. It is possible to de-activate the monitoring mode by pressing the button.
### Alerts
If the system is in monitoring mode and something suspicious happens, the system will send a message to the user using a Telegram Bot.
![Diagram](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/state_diagram.png)
# Technologies involved
The system is made by 2 main parts: the board and the cloud. More in detail you need:
- The IDE used to develop the project, [Arduino IDE](https://www.arduino.cc/en/main/software)
- The board [Arduino Uno WiDi REV2](https://store.arduino.cc/arduino-uno-wifi-rev2)
- The cloud chosen for the project, [ThingSpeak](https://thingspeak.com/)
- The service [IFTTT](https://ifttt.com/)
- The message app [Telegram](https://telegram.org/)

Make sure you have an IFTTT and ThingSpeak account, the Telegram App and have downloaded the Arduino IDE. Overall this is the schema of the application.
![Application schema](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/application_schema.png)
# DIY
In this section there are instruction about the actual implementation of the project. You will be guided through the implementation of the hardware and the setup of the software.
## The hardware
If you want to do the project in the same way I did it, make sure you have:
- 1 Arduino Uno WiDi REV2
- 1 Breadboard
- 1 DHT22 sensor
- 1 Light sensor LDR
- 1 Gas sensor MQ2
- 1 red LED
- 1 green LED
- 2 220 Ohm resistors
- 2 1000 Ohm resistor
- 1 OLED display 128x64 I2C
- 1 button
- Jumper cables
- [Arduino IDE](https://www.arduino.cc/en/main/software) correctly installed

### LED circuit
The image below shows how to make the circuit for a led. It is necessary to make 2 different circuits for the 2 LEDs. Connect the green led to the pin 8 and the red led to the pin 9.

Arduino | green LED
------------ | -------------
pin 8 | (through resistor) positive pole
GND | negative pole

Arduino | red LED
------------ | -------------
pin 9 | (through resistor) positive pole
GND | negative pole

![led circuit](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/led_circuit.JPG)
### DHT22 circuit
In the image below there is the circuit for the DHT22 sensor. Like in the image, use the pin 2 for data. No change needs to be done.
![dht22 circuit](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/dht_circuit.JPG)
### OLED display circuit
The image below contains the circuit to connect the OLED display. Do not use the A4 and A5 pins to for the communication to the display. Instead:

Arduino | OLED display
------------ | -------------
5V | VCC
GND | GND
SCL | SCL
SDA | SDA

![OLED circuit](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/oled_circuit.JPG)
### Light sensor circuit
Here it is the circuit for the light sensor. In the image the green cable connects the sensor with the pin A0. In the project the pin A1 was used instead.

Arduino | Light sensor
------------ | -------------
pin A1 | green cable

![light sensor circuit](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/photoresistor_circuit.JPG)
### Button circuit
You have to connect the button like in the example below with the only difference that the yellow cable must be connected with the pin 3 (instead of 2).

Arduino | Button
------------ | -------------
pin 3 | yellow cable

![button circuit](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/button_circuit.JPG)
### MQ2 gas sensor circuit
Here it is the circuit for the gas sensor. In the image the purple cable connects the sensor with the pin A5. In the project the pin A2 was used instead.

Arduino | MQ2 gas sensor
------------ | -------------
pin A2 | purple cable

![MQ2 sensor circuit](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/mq2_circuit.JPG)

### Overall hardware system
![overall hardware system](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/overall_system.jpg)

## The Cloud
One very important part of an IoT system is the Cloud. The cloud service used for this project is [ThingSpeak](https://thingspeak.com/). ThingSpeak is an IoT analytics platform service that allows you to aggregate, visualize, and analyze live data streams in the cloud. It is possible to send data to ThingSpeak from devices, create instant visualization of live data, and send alerts.

Before getting into the walkthrough, please make sure you already have an account or [create a new one](https://thingspeak.com/users/sign_up).

### Create a New Channel on ThingSpeak
Go to "Channels" in the upper menu, then choose "My Channels" and click on "New Channel".

![create new channel](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/new_channel.png)

Then, fill the fields like in the picture and click on "Save Channel" at the end of the page.

![save channel](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/save_channel.png)

Click on the newly created channel and save some useful information. Notice you have 4 views on your data but they are empty. Before sending data to the Cloud you need to save some secret parameters you will put in the "arduino_secrets.h" file. So, open your channel (if you did not), go on API Keys and copy the "Write API Key" and your "Channel ID". In the picture below they are marked as red.

> Make sure you do NOT share this information with other people. If you share this information, other people may have access to your private channel!

![api info](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/api_info.png)

### Update the "arduino_secrets.h" file
After you save your "Channel ID" and you "Write API Key" in the "arduino_secrets.h" file, you are able to flash and run the Arduino code of [this repository](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo). Notice how, each 20 seconds, when the green led is turned on, the information appears in the charts of the "Private View" of your channel.

## The IFTTT service
[IFTTT](https://ifttt.com/) (IF This Then That) is a platform which allows users to connect services togheter into Applets. Applets are specific things that can happen when you connect services. For example (It is not only a coincidence) it is possible to connect ThingSpeak to Telegram.

If you do not already have an IFTTT account, make sure you [create a new one](https://ifttt.com/join).

### Create your Applet
To create an Applet you can browse in the menu of your profile and click on "Create", or use [this link](https://ifttt.com/create).

![create applet](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/create_applet.JPG)

In the IFTTT interface click on "This" and, among all the services, choose "Webhooks", then "Receive a web request" and name it as you prefere. Now, in the interface, click on the "That" and browse for "Telegram", connect it to your profile (if you did not yet) and then select "Send message".

![telegram step](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/telegram_step.JPG)

This is the moment you actually need Telegram correctly installed, as shown in the picture above, because the message will be sent to the IFTTT Telegram Bot. So, search the Bot with the name @IFTTT in the search bar of the application and start it. Write the text below in the "Message text" field and disable the web page preview. Then complete the creation of the Applet
```
What: {{EventName}}<br>
When: {{OccurredAt}}<br>
The light is too low
```
## Connect ThingSpeak and IFTTT
![Application schema](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/application_schema.png)
The only connection missing in the schema of the application is the one between ThingSpeak and IFTTT.

### Get the url of your IFTTT Applet
Before you start, make sure you have the Key to your Webhooks service. Like we have seen above for ThinkSpeak, you need this Key to communicate with your Webhook. So, in your account menu, click on "My services" and browse for "Webhooks". Once you are in the Webhook page, click on "Documentation" and your key will be displayed in big letters in front of you, togheter with the url to make a GET request: `https://maker.ifttt.com/trigger/{event_name}/with/key/{your_secret_key}`. Change `{event_name}` with the name of your event and `{your_secret_key}` with your secret key.

> Make sure you do NOT share your Key with other people. If you share this information, other people may have access to your IFTTT Webhook service!

Now you have the url to make the request from ThingSpeak.

### Setup ThingSpeak to send a message to the IFTTT url
Go to the "Apps" menu, then choose "ThingHTTP" and select "New ThingHTTP" to start the creation procedure. In "name" field, write the name of your ThingHTTP request (in my case "Lab of IoT project alert") and in "URL" write the url of your Webhook you created in the previous paragraph. Then save.

![thinghttp](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/thinghttp_created.JPG)

### Make the "Lab of IoT project alert" to run at every new entry
Go to the "Apps" menu, then choose "React" and select "New React". Then fill the fields. Here it is shown the procedure to create a reaction to a too low light value. It is possible to create different reactions to diffent conditions. The procedure is detailed, here there is an overview with the correct setup. Ignore the values not reported.

React Name: 
     `React on too low light`;<br>
Condition Type:
 `Numeric`;<br>
Test Frequency: `On Data Insertion`;<br>
Condition:<br>
      If channel:
                `Lab of IoT project`;<br>
                field:
                `3(light)`;<br>
                `is less than`;<br>
                `10`;<br>
Action:         `ThingHTTP`;<br>
                then performing ThingHTTP
                `Lab of IoT project alert`;<br>

Then save.
![react](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/react_created.JPG)
Turn on the project and press the button to turn on the green light. Covering the light sensor for a while you should receive, on your IFTTT Bot Telegram chat, this message:
![telegram message](https://github.com/CarmineDAlessandro/IoT-House-Monitoring-System-Demo/wiki/trigger.JPG)