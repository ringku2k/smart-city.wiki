**# Smart Traffic**
Introduction: This system is the solution for Automated City Traffic management and Monitoring and controlling using RFID, Sensor,GPS, hybrid  Network System. It solves the major problem of Traffic Management, Automatic vehicle identification, Speed recognition, Public Activity of a city. 
# Implementation View -1
![v1](https://github.com/ringku2k/smart-city/blob/master/stp-1.png)
**## Sort Description:**
1.	In this view the Camera zone capture the video of vehicle and public and send it to main Application server.
2.	The camera also detects the density of vehicle by using Density calculator algorithm.Also speed by speed recognition algorithm 
3.	The RFID zone will detect the Authorized and Registered tag attached with vehicle for location detection.
4.	The server system then sends various location video captured by the camera zone and RFID zone to the large display screen with Traffic analysis report.
5.	Server system also sends the Traffic analysis report and static or real time video to the VIP & Security location by using cellular network.
6.	The main server system connected with backbone network and cellular network. RFID/ Camera zone and mobile client also connected to this Server network using Ethernet,GPRS,CDMA,EDGE,WiMax technology.

## Some solution scenario covers  like:

1.	The system can take video footage of vehicle and Public activity from different location of Dhaka city.and show the analysis in control room also can be in large billboard display in important places.
2.	It will display the Traffic  activity in a large display screen also in remote station 
3.	The system can monitor the traffic rules and regulation of vehicle and public activity.
4.	It can also measure the vehicle speed and number plate of a vehicle
5.	The system can collect  the real time traffic data and make proper and required analysis.

**### How the Project Help Public, VIPs’, Traffic administration  **

1. The General public can view the real time video footage on large screen as a result they can take decision to choose their way, also help them to understand or calculate or estimate time and location.
2. The VIPs car has more capability to understand Traffic situation by watching Traffic analysis report
On their car monitor. This monitor can be a laptop or built-in network thin client pc
3. The VIPs cars or who get the support can also watch the real time video footage of present traffic situation or the traffic alert on their Car Monitor system. It can also get the alternative road direction by dynamic or static mapping.
4. It can also provide the facilities of can tracking whether its stolen or kidnapped.
5. the system provide car speed measurement features or can restricted unauthorized driving. 
6. The system supports fast and easy detection of dangerous objects as, for instance, weapons and explosives, drugs and contraband as well as safety or quality defects.

## Tracking implementation overview 

This is the concrete  RFID+GPS vehicle tracking system comprises Active UHF RFID tags attached to the windshields of vehicles, and UHF readers  installed on fixed overhead or roadside structures identifying cars in motion. With this vehicle tracking system, car information can be automated gathered to enable vehicle management to be more efficient and safe.
As a part of this RFID vehicle tracking system, RFID windshield tag is excellent for real time vehicle tracking. tag has a unique ID cater for the secure operation of this RFID vehicle tracking system.
1. This system locates the Vehicle on the city by the use of GPS and sends the co-ordinates (Longitude & Latitude), Time and Vehicle speed to the owner of the vehicle using GSM Modem. (GPS+GSM+Microcontroller)
2.Acquisition of vehicle’s location information (latitude longitude) after specified time interval.
3. Transmission of vehicle’s location and other information (including ignition status, door open/close status) to the monitoring station/Tracking Server after specified interval of time.

## System Implementation:
A.	Vehicle Unit :
This is main part of the system and it will be installed into the vehicle. It is responsible for capturing the following information for the vehicle 
1.	Current vehicle location  
2.	Vehicle Speed
3.	Door open/close status 
4.	 Ignition on/off status
5.	Transmit data to server 
B.	GPS Receiver
1.	Capture the current location and vehicle speed
C.	Central Processing unit/RFID
1. Controlling door open/close status
2. Controlling Engine ignition 
3. Receive command from the server 
    D. Data Transceiver
	1. Transmit data to server 
     E.Data analysis
1. Data analysis is done through software application. A GIS mapping component is also an integral part of the vehicle tracking system and it is used to display the correct location of the vehicle on the map. 
Information flow:
•	control the location of vehicle 
•	control the trip parameters of vehicle; 
•	control the trip distance; 
•	display the location of vehicle 
•	control the tracks of vehicle; 
•	control the vehicle utilization (working hours) 
•	control the activity of vehicle 
•	control the works day of drivers or operators, its activity and each working steps 
•	prevent non authorized use of of vehicle 

## implementation view 

![car detec](https://github.com/ringku2k/smart-city/blob/master/cars-d-t.png)

Sort Description:
1.	In this view the system will detect the number plate and speed of vehicle by using motion sensor algorithm.
2.	For this scenario the vehicle will be attached with RFID tag
3.	Speed detection algorithm also applied for speed measurement
4.	The system also detect traffic rules violation 

implementation model view 
view 1
![v1](https://github.com/ringku2k/smart-city/blob/master/modelvw1.png)
view 2
red light violation detection and recording 
![v2](https://github.com/ringku2k/smart-city/blob/master/modelvw2.png)
view3
Number plate recognition VNPR Process.
![v3](https://github.com/ringku2k/smart-city/blob/master/modelvw3.png)

# General Object Recognition Method
*
1.	Motion Detection
1.a  Environmental Modeling 
	1.a.a background Subtraction 
	1.a.b  temporal Differencing  
1.b Object Classification 
	1.b.a Shape Based 
	1.b.b  Motion based 
2. Description Behaviors
	2.a Behavior Understanding 
	2.b natural Language  
	3.b Description of behavior 
3. Object Tracking 
	3. a region based 
	3.b Active Counter based 
	3.c  feature based 
	3.d Model based 
	4.e RF data based 
4. Personal Identification for visual surveillance
	4.a Model based method 
	4.b  Statistical methods 
	4.c  Physical parameter based methods
	4.d  Temporal Motion based methods 

