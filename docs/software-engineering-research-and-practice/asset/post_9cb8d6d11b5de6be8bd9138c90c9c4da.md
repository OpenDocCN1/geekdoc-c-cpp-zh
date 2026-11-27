
## INTELLIGENT PLANT WATERING SYSTEM FOR RURAL FARMERS

John Samuel N¹, Okonigene Robert E², Samuel Peters C³, Okopujie Kennedy⁴, samuel.john@covenantuniversity.edu.ng¹, robokonigene@aauekpoma.edu.ng², sampet_halle09@yahoo.com³, kennedy.okopujie@covenantuniversity.edu.ng⁴

¹,³,⁴ Department of Electrical and Information Engineering, College of Engineering, Covenant University, Ota, Ogun State, Nigeria. ² Department of Electrical and Electronics Engineering, Faculty of Engineering and Technology, Ambrose Alli University, Ekpoma, Edo State, Nigeria.

### Abstract

This is an ongoing research study work. The objective of this study is to build an intelligent plant watering system for rural farmers. The study considered the availability of water supply in specific regions for five years. Also vital parameters statistics necessary for proper growth of each plant are stored in the system database over the same period. Our study is primarily being guided by observations made in the rainfall pattern, different weather conditions, and environmental situation across the regions in the Northern and Southern parts of Nigeria. The target audience are farmers. Therefore, our task is to portray a system that is affordable, portable and reliable to these farmers. The complexity and stability of the system notwithstanding, overall, this study “Intelligent Plant Watering System for Rural Farmers” is being carried out to provide the rural farmers with a cheap, durable, power efficient, affordable, reliable, flexible, efficient and high performance intelligent plant watering system. Although this study is divided into three major groups, however, in this paper we try to present a subgroup that deals with soil moisture and fertility. The system based on its available statistics sets the various limits for the soil moisture, temperature and fertility. These features in the system ensure that water for irrigation is effectively managed and allowed to flow during specified temperature range. Also the soil fertility is properly regulated. This paper discussion focuses on the soil moisture and temperature.

### Keywords

Irrigation, soil moisture, environmental temperature, microcontroller, artificial watering

## 1 INTRODUCTION

The required soil moisture is dependent on the type of plant. This is due to the fact that plants depend on water amongst others to survive. Water is extremely important to the existence of all living things. As simple as it is, the unique properties of water and its ability to appear in various forms makes it very essential in the many chemical reactions that take place, here on earth. One of these reactions is photosynthesis, the most important chemical reaction to physical life [1]. The basic process of photosynthesis can be represented as follows:

CO2 + H2O light -> C6H12O6 + O2
Carbon Dioxide Water Glucose Oxygen

Plants need water, with other compounds and under certain circumstances, to produce energy. Almost every other living thing depends on this simple process of plant nutrition to survive [2].

To produce enough energy, plants synthesize the chemical compounds derived from the soil in the presence of Carbon dioxide, water and sunlight. It means that this process, photosynthesis, cannot take place without the presence of water. Thus, the soil around the plant should be wet regularly for the plant to produce energy regularly [3].

There are two basic methods of watering namely:
- The natural method
- The artificial method (Irrigation)

The artificial method (Irrigation). The main source of natural watering is the rainfall. During rainy seasons, plants rely comfortably on the availability of rainfall. But plants cannot solely rely on this system of watering as there is no rainfall every day throughout the year. Moreover, there are regions in Nigeria where there is very little rainfall throughout the year. Such regions are known as arid regions or zones [4]. It is important to note how climate has varied and changed in the past twenty years. An idea of the monthly mean historical rainfall and temperature data is necessary in order to understand the baseline climate and seasonality by month, for specific years, and for rainfall and temperature. In this study, the observation was that the mean historical monthly temperature for Nigeria during the time period 1995-2015 was lowest at 22°C in January and highest at 30.6°C in April. Equally, within this period the mean historical monthly rainfall was lowest at 7.1 mm in February and highest at 232 mm in August [5-9]. A good way to provide adequate irrigation through artificial means is the automated irrigation system using a microcontroller to supervise the process. This system is also efficient in saving of water, as the microcontroller ensures that the exact amount of water needed to saturate the soil when dry is provided. This is done by the help of a moisture sensor which ensures that water is supplied to the soil when the soil moisture goes below a certain fixed level. The moisture sensor sends information about the soil moisture to the microcontroller. The microcontroller then receives the information, and then turns the solenoid valve on or off based on the information signal received.

The aspect of the study discussed the plant watering system that provides water in stipulated quantity when needed by the soil. With this system in place, the farmer, gardener or caretaker does not have to involve much effort in ensuring that the plant(s) are well watered. In the process it also determines the soil temperature. Temperature sensors are placed into the soil and configured with the microcontroller. The system during irrigation allows water flow only at low temperatures. This reduced the water loss due to evaporation. [10].

Irrigation is the artificial application of water to the land for various purposes which may include crop cultivation, re-vegetation of disturbed soils in dry areas and during periods of inadequate rainfall, and maintenance of landscapes.

With the invention of sensors and transducers, a great opportunity has been achieved for the application of electronics to solving physical day-to-day problems. Through the invention of soil moisture sensors and transducers, the real-time soil moisture status can be electronically monitored and same information can be used to determine the water requirement and through actuators, induce irrigation. Different approaches have been undertaken to manage irrigation using electronics. The task also includes the use of soil moisture sensor basic operating principles to produce a cheaper irrigation system for rural farmers.

## II. PROCEDURE FOR DATA COLLATION

This part of the system is designed to manage irrigation based on response to the real-time status of the soil moisture. The system will cause the soil moisture to always be in a certain range suitable for proper crop development.

The underlying principle in this case is simple. It consists of the moisture and temperature sensors, the microcontroller, the Liquid Crystal Display, and the solenoid valve. The microcontroller converts the analog signals sent by the moisture sensor buried in the soil into digital values. It then compares this value with the accustomed value that represents the lowest allowable moisture content in the soil. For different plants the system reads the sensor value. Below the minimum set value, the microcontroller sends a "HIGH" signal to the solenoid valve to trigger it on. Also, when the sensor reads a value above the set value representing the maximum allowable moisture content in the soil, the microcontroller sends a "LOW" signal to the solenoid valve thereby causing the valve to be turned off. The temperature sensor ensures that the soil is watered when the temperature of the environment is below a preset value. All the reference information regarding the data that will be required by the microcontroller to make feature decisions about the soil moisture, temperature and fertility are stored in the database. The data are from the five years studies.

## III. THE IRRIGATION CONTROL SYSTEM

![](img/c6b1bfa9df48bd78e0ae00d345623c12_206_0.png)

### A. The Sensing Unit

Figure 1 is the block diagram of the circuit for irrigation system. The sensing units are responsible for the detection of the presence of the physical parameters and converting same to electrical form for processing. The physical parameters of interest are the soil moisture, and the ambient temperature.

### B. The Soil Moisture Sensor

The soil moisture sensor utilized has its voltage output proportional to the quantity of water in the soil. Its specified supply voltage is from 3.3V to 5V and with this spec, it gives an output voltage of between 0V to 2.3V for the full range of complete dryness to submersion in water. Its rating for maximum operating current is 0.15A. Its output is fed into the analog-to-digital converter (ADC) input of the microcontroller.

### C. The Temperature Sensor

The temperature sensor used in this circuit is the LM35 temperature transducer. It is a precision temperature transducer with a linear voltage output over the range of -55 °C to 150°C [13]. Its favourable property is its linearity and step-wise sensitivity. It has a sensitivity of 0.01V/°C starting from 0°C hence its temperature can easily be calculated. The output of the transducer is applied to the ADC segment of the microcontroller for processing.
