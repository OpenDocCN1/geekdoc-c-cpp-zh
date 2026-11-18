equipped with its individual sensors to collect the measurements of soil moisture, temperature, humidity and illumination.

A smartphone APP is to be developed as a smart user-interface to emulate the pet of plant. The smart plant is emulated as a pet to interact with its user such as looking for user, guiding user to take care of this plant, alerting user about the need of this plant. Thus the plant will search its user by scanning Bluetooth channels to find out the user and connect the user by smartphone. Then the plant will remind its user to (1) water properly according to the soil moisture and humidity, (2) move it for sunshine or out of sunshine. The developed interactions make user easy to take care of plants and enjoying the fun of nursing plants.

![](bbox=[0.35, 0.26, 0.66, 0.4])

Fig. 4. A prototype of the proposed smart plant.

A series of experiments will be implemented to verify the performance of the developed hardware and software. The details will be presented in the next section.

# ## 4 Experimental Results

In this section, we first the convenience of user interface and measurement accuracy are verified. The prototype is composed of an Arduino UNO with Bluetooth and Wifi NICs. The Arduino UNO is cheap but high-performance. The UNO is with an ATmega-328 controller on 16MHz, 32KB Flash, 2KB Memory, 1KB EEPROM. The UNO connects the four sensors through two ADC channels and two GPIO pins. These interfaces are as described in Table 1. The prototype is exposed in open space in a whole day to collect the related measurements, as shown in Fig. 4. First, we would like to check the performances of four soil moisture sensors as shown in Fig. 5.

In this experiment, there are four type of moisture sensors labelled as A, B, C, D. Type A and B are long sensors with a large gap and a small gap, respectively. Type C and D are short sensors with a large gap and a small gap, respectively. The four sensors are as shown in Fig. 2. The performance curves are presented in Fig. 5. The soil moisture is measured and normalized in percentage. As shown in Fig. 5, this experiment is operated for 24 hours. We water the pot on 9:50 after an 8-hour no-watering period as a baseline of measurement. The four moisture curves rise to the top around 15:00 and decrease to the steady after 12 hours from the watering time. The measured soil moistures measured by Type A and B are higher than that by Type C and D. The reason is because some water stays near the pot bottom due to gravity and the sensors