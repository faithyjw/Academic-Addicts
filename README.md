# Academic Addicts
<p align="center"><img src="logo.png" width="350"></p>

## Overview
Designed and developed a Smart Study Café prototype that automates daily operations, monitors environmental comfort and security, and sends real-time data to a database and dashboard for tracking.
-	Duration: Nov 2022
-	Role: IoT Developer
-	Skills: C++, JavaScript
-	Software: Node-RED, MySQL, Telegram, DIY Layout Creator
-	Hardware: Raspberry Pi 3, Grove DHT11 Sensor, Grove LCD RGB Backlight, Grove Light Sensor, Grove Sound Sensor, Grove Piezo Buzzer, Grove Ultrasonic Ranger, Grove Red LED, Passive Infrared Sensor (HC-SR501), Micro Servo Motor SG90
-	Demonstration: [video](https://youtu.be/C6JXTqokK4c)

## Project Scope
Build an automated system to manage and streamline operations through sensors and actuators, send out interactive notifications via Telegram Bot, log real time data to MySQL database, and display live data visualizations in the Node-RED dashboard.

## Project Functionalities
### Grove LCD RGB Backlight
-	Displays welcome message
-	Displays Singapore’s local time
-	Node-RED dashboard: shows analogue clock and digital clock

### Passive Infrared (PIR) Sensor (HC-SR501) & Grove Piezo Buzzer
-	Purpose: acts as the security alarm
-	Sends data between 2100 to 0430 SGT
-	If PIR sensor sensed motion, piezo buzzer makes a high frequency noise
-	Node-RED dashboard: pop up notification “ALERT ALERT + Burglary Alarm Activated!”
-	Else, no sound emits from the piezo buzzer and no notification will be sent

### Grove Ultrasonic Ranger & Micro Server Motor SG90
-	Purpose: to open the doors automatically when there’s incoming customers
-	If Grove Ultrasonic Ranger value <8cm, micro server motor moves by 90 degrees to pull the door
-	Node-RED dashboard: display line chart
-	MySQL database: shows value + date & time it was created

### Grove Ultrasonic Ranger 2
-	Purpose: to be informed of the numbers of table available and customers present
-	If Grove Ultrasonic Ranger value <3 cm, Node-RED dashboard displays “Tables Available: All Full” message 
-	If Grove Ultrasonic Ranger value <10 cm, Node-RED dashboard displays “Tables Available: Only One Table” message
-	Else, the message shows “Tables Available: All Empty”
-	MySQL database: shows value + date & time it was created

### Grove Light Sensor & Grove Red LED
-	Purpose: to turn on the lights automatically when it is dark 
-	If Grove Light Sensor sense > 300, Grove Red LED turns on
-	Node-RED dashboard: “Light Status Turned ON”
-	Else, Grove Red LED remains off and it will show, “Light Status Turned OFF” 
-	MySQL database: shows value + date & time it was created

### Telegram Bot Commands & Output
- /start – “Hello and Welcome to the Academic Addicts Telegram Bot! How may we help you today? :)”
- /menu - *Sends the menu pic* + “Here’s our menu! 😋 We’re special for our delicious pizzas and homemade coffees 🍕☕ Feel free to call our waitresses, once you’re ready to order 💚”
- /enquiries – *sends google form URL for feedbacks, suggestions, and questions*

#### Grove DHT11 Sensor
- Purpose: to hydrate customers during warm weather
-	If Grove DHT11 Sensor sensed temperature >30°C, it will send a question, “Temperature has been detected for more than 30°C…Would you like a cup of water to hydrate yourself?”
-	Users are presented with 3 options along with its respective outputs:
    1. Yes please :> → “One cup of water coming right away! :)”
    2. No thanks! :) → No message
    3. Later please :D → 1 hr delay before sending the question again
-	Node-RED dashboard: display gauge charts of temperature and humidity values
-	MySQL database: shows both values + date & time it was created

#### Grove Sound Sensor
-	Purpose: to have a comfortable and conducive spot to study
-	If Grove Sound Sensor value > 650, it will send a message: “Apologies for any inconveniences or disturbances, but high level of noise has been detected so please help to keep it down as there are others who are studying…Thank you so much for your cooperation”
-	Node-RED dashboard: displays line chart
-	MySQL database: shows value + date & time it was created
