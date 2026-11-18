

Balanced System, the patient will try to maintain his/her balance while standing on the foam platform while at the same time receiving visual feedback from the smart phone screen. When the patient is about to fall, the center of gravity will move out of a pre-defined range as can be seen on the phone screen. The phone screen can be placed on a fixed shelf against a wall in front of the standing patient above our foam platform. The phone can be placed on a tripod or a shelf. The specifications are described in the picture in the following page.

## 3.3 Justification

Bluetooth will be the data transmission component of this product. This will assure the product's mobility and portability. Pressure sensors are placed in a foam platform. These sensors are placed in a strategic way to measure the stability of the foot; this will indicate the user's level of balance. The data is transmitted securely from the sensors to the smartphone via Bluetooth technology. It will be processed in the application where the balance results will be computed. The encrypted data will be stored offline within the phone and in the cloud.

The pressure sensors provide data that show the changes in foot movement on the foam platform. The movement of the foot on the platform indicates the user's balance. This data will be analyzed to determine the probability of the user falling. The sensors are placed in the foam in such a way that the foam material does not interfere with the accuracy of the data.

Foam is an inexpensive material that allows for easy pressure detection. Foam was used to create instability in the platform where the subject stands. A person with better balance will be able to stand on the foam for a longer period whereas a person with lower balance will move more and will not be able to stand on the foam for a longer period.

An overview of our system is evident from the following figure.

![](img/207b1156b3e1975e9436d1783250becc_2019_0.png)

Fig. 1. Our proposed System

## 3.4 Flow of Data

Following figure illustrates how the data flows in our system.

![](img/207b1156b3e1975e9436d1783250becc_2020_0.png)

Fig. 2. Mobile balance monitoring system flow chart

## 4 System Architecture

This balancing system was created to emulate the accuracy of traditional methods of analyzing balance while providing the flexibility and usability of a mobile app. The system consists of five major components which are sensors, a foam pad, Bluetooth module, an Arduino and an Android Device. Each of these components contributes to data collection or data delivery. The sensors allow the system to collect real-time data about the users' state of balance. The sensors are placed on a foam pad which is used to induce imbalance in the user. Once the user steps on the mat they begin to stabilize themselves. The data is sent from the sensors to the Arduino and through the Bluetooth module. The module will then send the data to the android device where the data is stored and results are displayed to the user. The components for this balancing system were selected to provide the most cost-effective and precise way to collect data about the user's balance.

### 4.1 Foam Pad

Traditional methods of determining a person's state of balance involves making a person attempt to keep their balance while a large and expensive contraption that creates an unstable environment. The foam pad is a crucial system component that serves as an inexpensive platform used to induce user imbalance. When the user places their foot on the pad they will immediately feel the effect that the foam material has on their balance. Their ability to stabilize themselves on an unstable platform will indicate the measure of the person's balance. The foam pad is 45"x8"x3". It currently is made for an average adult sized foot. The foam pad provides a practical solution to traditional balancing platforms.

### 4.2 Sensors

The pressure sensors allow this balance monitoring system to collect and analyze real-time data quickly and efficiently. Three sensors were placed on a foam pad to detect the users' state of balance. We used flexiforce pressure sensors to detect user imbalance. These sensors were ideal for our prototype because they were Arduino compatible, and could detect small units of pressure. When the user steps one foot on the pad they are going to immediately begin stabilizing themselves. When a person is off balance the foot begins to quiver and pressure is infrequently applied to different areas of the foot. The sensors were placed strategically on the pad in order to collect the most useful data. The sensors were placed at the left or right of the metatarsal arch rise (depending on which foot) and the heel. These pressure points are commonly used when a person is trying to balance themselves. If the data from the sensors showed that the pressure on one or more of the sensors varied sporadically we could infer the user's state of imbalance. The data from the sensor is captured through an analog input on the Arduino board.

### 4.3 Arduino

Arduinos are ideal for prototyping. We chose to use the Arduino Uno to assist with wireless data collection. The hardware used to collect and transmit the sensor data includes a breadboard, electrical wire and 1 MegaOhm Resistors and the pressure sensors (see figure 3). The Arduino code runs an infinite loop where the data is converted from analog to voltage. The values that are read in are transmitted via the Bluetooth mate module at real time.

![](img/207b1156b3e1975e9436d1783250becc_2021_0.png)

Fig. 3. Fritzing Wiring Diagram

### 4.4 Bluetooth module

The Bluetooth module used for this project was the RN-42 Bluetooth Mate Silver. It was ideal for our prototype because it works as a serial (RX/TX) pipe. This Bluetooth module was compatible with the Arduino Uno and allowed for seamless passing of the serial stream to the output on the android device.

![](img/207b1156b3e1975e9436d1783250becc_2022_0.png)

Fig. 4. Circuit of Bluetooth module

Once the user connects the android device with the Bluetooth module, the sensor data is streamed through the Bluetooth module and read in by the java code.

Below is an image of our prototype.

![](img/207b1156b3e1975e9436d1783250becc_2022_1.png)

Fig. 5. Balance System Prototype

### 4.5 Android Device

The mobile application was configured for an android mobile phone. The application was built on object-oriented java code. Once the data is sent from the Bluetooth module to the device, the data is parsed to differentiate which sensor the data came from. The data is then placed in a spreadsheet for further analysis.

## 5 Discussion

Our collected data shows that pressure data variation can be used for determining imbalance of older adults. However, detailed rigorous analysis with large number of subjects have not been conducted yet.

## 6 Conclusion and Future works

Our system relies on pressure data variation and tries to determine imbalance from these data. However, we plan to place accelerometer on the foam. We believe that if a person has a poor balance he will cause more vibration in the foam and this will be reflected in the accelerometer data. We are currently working to include accelerometer in our system. There is already a system [1] that uses mobile phones only to determine balance. However, it requires the users to follow rigorous instructions by trained personnel before the data can be interpreted. Also, it may not be very suitable for older adults as they may not be able to follow those instructions.

## Acknowledgements

This work is partially supported by TUNGHAI UNIVERSITY “The U-Care ICT Integration Platform for the Elderly – No.103 GREEns 004-2”, 2014.

## References

- 1. Stevens JA, Corso PS, Finkelstein EA, Miller TR. The costs of fatal and nonfatal falls among older adults. Injury Prevention 2006a;12:290–5
- 2. Hayes WC, Myers ER, Morris JN, et al. Impact near the hip dominates fracture risk in elderly nursing home residents which fall. Calcified Tissue International 1993; 52:192–198.
- 3. Centers for Disease Control and Prevention, National Center for Injury Prevention and Control. Web-based Injury Statistics Query and Reporting System (WISQARS) [online]. Accessed August 15, 2013.
- 4. Testing of a long-term fall detection system incorporated into a custom vest for the elderly. Bourke AK, van de Ven PW, Chaya AE, Olaihgin GM, Nelson J. ConfProc IEEE Eng Med BiolSoc 2008; 1: 2844-7.

