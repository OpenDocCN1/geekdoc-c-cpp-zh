moisture goes below a certain fixed level. The moisture sensor sends information about the soil moisture to the microcontroller. The microcontroller then receives the information, and then turns the solenoid valve on or off based on the information signal received.

The aspect of the study discussed the plant watering system that provides water in stipulated quantity when needed by the soil. With this system in place, the farmer, gardener or caretaker does not have to involve much effort in ensuring that the plant(s) are well watered. In the process it also determines the soil temperature. Temperature sensors are placed into the soil and configured with the microcontroller. The system during irrigation allows water flow only at low temperatures. This reduced the water loss due to evaporation. [10].

Irrigation is the artificial application of water to the land for various purposes which may include crop cultivation, re-vegetation of disturbed soils in dry areas and during periods of inadequate rainfall, and maintenance of landscapes.

With the invention of sensors and transducers, a great opportunity has been achieved for the application of electronics to solving physical day to day problems. Through the invention of soil moisture sensors and transducers, the real -time soil moisture status can be electronically monitored and same information can be used to determine the water requirement and through actuators, induce irrigation. Different approaches have been undertaken to manage irrigation using electronics. The task also includes the use of soil moisture sensor basic operating principles to produce a cheaper irrigation system for rural farmers.

# II. PROCEDURE FOR DATA COLLATION

This part of the system is designed to manage irrigation based on response to the real-time status of the soil moisture. The system will cause the soil moisture to always be in a certain range suitable for proper crop development.

The underlying principle in this case is simple. It consists of the moisture and temperature sensors, the microcontroller, the Liquid Crystal Display, and the solenoid valve. The microcontroller converts the analog signals sent by the moisture sensor buried in the soil into digital values. It then compares this value with the accustomed value that represents the lowest allowable moisture content in the soil. For different plants the system reads the sensor value. Below the minimum set value, the microcontroller sends a "HIGH" signal to the solenoid valve to trigger it on. Also, when the sensor reads a value above the set value representing the maximum allowable moisture content in the soil, the microcontroller sends a "LOW" signal to the solenoid valve thereby causing the valve to be turned off. The temperature sensor ensures that the soil is watered when the temperature

of the environment is below a preset value. All the reference information regarding the data that will be required by the microcontroller to make feature decisions about the soil moisture, temperature and fertility are stored in the database. The data are from the five years studies.

# III. THE IRRIGATION CONTROL SYSTEM

![](bbox=[0.55, 0.23, 0.88, 0.41])

# A. The Sensing Unit

Figure 1 is the block diagram of the circuit for irrigation system. The sensing units are responsible for the detection of the presence of the physical parameters and converting same to electrical form for processing. The physical parameters of interest are the soil moisture, and the ambient temperature.

# B. The Soil Moisture Sensor

The soil moisture sensor utilized has its voltage output proportional to the quantity of water in the soil. Its specified supply voltage is from 3.3V to 5V and with this spec, it gives an output voltage of between 0V to 2.3V for the full range of complete dryness to submersion in water. Its rating for maximum operating current is 0.15A. It output is fed into the analog-to-digital converter (ADC) input of the microcontroller.

# C. The Temperature Sensor

The temperature sensor used in this circuit is the LM35 temperature transducer. It is a precision temperature transducer with a linear voltage output over the range of -55 °C to 150°C [13]. Its favourable property is its linearity and step-wise sensitivity. It has a sensitivity of 0.01V/°C starting from 0°C hence its temperature can easily be calculated. The output of the transducer is applied to the ADC segment of the microcontroller for processing.