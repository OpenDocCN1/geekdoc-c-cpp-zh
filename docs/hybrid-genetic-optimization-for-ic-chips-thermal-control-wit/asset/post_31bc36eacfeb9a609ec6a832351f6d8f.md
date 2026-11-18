
### TABLE 2.4 Parameters Selected for the Present Study

| S. No. | Parameters | Various Methods Available | Selected Parameters |
| :--- | :--- | :--- | :--- |
| 1. | Cooling technique | Phase change material (PCM) Air cooling/liquid cooling/ micro-/mini-channels | Air cooling + PCM |
| 2. | Modes of heat transfer | Natural convection Forced convection Mixed convection | All modes of heat transfer |
| 3. | Mounting of chips | Flush mounting Protrude mounting | Protrude mounting |
| 4. | Size of chips | 1D chips 2D chips 3D chips | 3D chips |
| 5. | Geometry of chips | Symmetric Asymmetric | Asymmetric |
| 6. | Arrangement of chips on board | Horizontal Inclined Vertical | Orientation of substrate board 0°, 30°, 60°, and 90° |
| 7. | Analysis of chips | Constant heat rate (q) Constant heat flux (q.) Constant heat generation (q.) | Constant heat generation (q.) |
| 8. | Experimental investigation | | |
| 9. | Numerical investigation | ANSYS Icepak (Fluent) Gambit Ansys (FEA) COMSOL Flotherm | ANSYS Fluent |
| 10. | Optimization technique | DOE ANN, GA Fuzzy logic Taguchi method | ANN + GA |

![](img/12a934dab12830808d1d8af52616faa3_58_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Experimental Facility

### 3.1 INTRODUCTION

This chapter elucidates the details about the experimental facility used for the present study along with the methodology to carry out the experiments under the different heat transfer modes using both air and phase change material (PCM). The uncertainties associated with the measurement of various parameters of the experiment are also explained. To begin with, the chapter highlights the design and selection of the integrated circuit (IC) chips and switch-mode power supply (SMPS) board used for the present analysis. For a better understanding, the chapter is classified into the following sections:

- Selection of the IC chips and SMPS board
- Design of the IC chips and SMPS board
- Experimental facility
- Instrumentation
- Experimental methodology
- Uncertainty analysis

### 3.2 SELECTION OF THE INTEGRATED CIRCUIT CHIPS AND THE SWITCH-MODE POWER SUPPLY BOARD

The selection of the Switch mode power supply (SMPS) board on which the IC chips are mounted is extremely important for the electronic cooling application. The SMPS board converts the main power using the switching

![](img/12a934dab12830808d1d8af52616faa3_60_0.png)

FIGURE 3.1 Different components placed on the SMPS board.

devices and supplies the required voltage or current for the effective working of the IC chips and other components such as an inductor, capacitor, metal oxide semiconductor field effect transistor (MOSFET), and transformer. Figure 3.1 shows the different components mounted on the SMPS board (Mathew and Hotta (2018)).

The SMPS board selected for the present study is designed and developed for the central processing unit (CPU) application powered by solar energy. Figure 3.2 shows the electronic computer-aided design (ECAD) layout of the SMPS board. The ECAD layout is then converted to the mechanical CAD model with the actual size of the components using the ANSYS Icepak (version: R-15), as shown in Figure 3.3. The power rating of each component mounted on the SMPS board is then studied and the seven asymmetric rectangular IC chips (which are the highlights of the present study) are identified. The dimensions of all the seven IC chips (designated as U) and the SMPS board (referred to as substrate board) are given in Table 3.1. The power rating and size of the selected IC chips are fetched from the datasheet of each IC chip, respectively (Texas Instruments, 2002; 2014) and Vishay (2002)). The selected IC chips are designated as U1–U7, as shown in Figure 3.4.

![](img/12a934dab12830808d1d8af52616faa3_61_0.png)

FIGURE 3.2 Electrical CAD design of the SMPS board.

![](img/12a934dab12830808d1d8af52616faa3_61_1.png)

FIGURE 3.3 Mechanical CAD layout of the SMPS board.

### TABLE 3.1 Specifications of Different Components Mounted on the SMPS Board

| Components | Dimensions (l x w x t), cm | Heat flux (q), W/cm² |
| :--- | :--- | :--- |
| U1 | 1.045 x 0.76 x 0.265 | 2.518 |
| U2 | 0.5 x 0.4 x 0.175 | 5.46 |
| U3 | 1.016 x 0.762 x 0.355 | 0.058 |
| U4 | 1.016 x 0.762 x 0.355 | 0.058 |
| U5 | 1.05 x 0.76 x 0.265 | 2.005 |
| U6 | 0.5 x 0.4 x 0.175 | 4.15 |
| U7 | 1.965 x 0.65 x 0.343 | 0.082 |
| Substrate board | 15.24 x 10.16 x 0.164 | NA |
| Enclosure | 30 x 15 x 10 | NA |

![](img/12a934dab12830808d1d8af52616faa3_62_0.png)

FIGURE 3.4 Final layout of SMPS board with IC chips.

### 3.3 DESIGN OF THE INTEGRATED CIRCUIT CHIP AND THE SWITCH-MODE POWER SUPPLY BOARD

### 3.3.1 Design of Integrated Circuit Chips

The aluminium blocks are used to mimic the actual IC chips and are called heat sources. The power input (heat input) to the IC chips is facilitated using a heater with 80/20 coil-type Nichrome wire (80% nickel and 20% chromium). The heater wires (covered with Teflon tape for insulation) are placed inside the groove made on the IC chip’s bottom face, as shown in Figure 3.5. The edge thickness for all the sides at the bottom face of each IC chip is maintained uniform as 1 mm. The slots are provided at the bottom

![](img/12a934dab12830808d1d8af52616faa3_63_0.png)

FIGURE 3.5 Cavity on the bottom face of each IC chip.

face of each IC chip for placing the thermocouple wires and heater wires which are further connected to a DC power source. A mixture of the thermal paste and Araldite is used to keep the thermocouple wires and heater wires intact inside the IC chip cavity. The layout of a particular IC chip U7 is shown in Figure 3.6. The final layout of the IC chip with the thermocouple and the heater wires is shown in Figure 3.7.

The K-type thermocouples are employed to measure the temperature of the IC chips. A rectangular slot is provided on the edges of all the IC chips to place the beaded thermocouples. Two more slots are made on the IC chips to place the heater wires which are further connected to a DC power source. The ice point and boiling point of water are the standards used to calibrate each thermocouple using a standard mercury thermometer. The

![](img/12a934dab12830808d1d8af52616faa3_63_1.png)

FIGURE 3.6 Design of the IC chip U7.

temperature measurement error is found to be ± 0.2°C. The other end of the thermocouples is connected to the temperature logger (Make: UniPro Log Plus). One thermocouple is placed at the bottom of each IC chip and two are on the substrate board to measure the board temperature (Matthew and Hotta (2021a)).

### 3.3.2 Design of the Switch-Mode Power Supply (Substrate) Board

The substrate board is divided into seven rows and five columns (7 × 5) for arranging the seven asymmetric IC chips on it. The dimensions of the substrate board showing the 35 positions (11–75) are shown in Figure 3.8. Out of the seven IC chips, three are dissipating very low power, i.e. U3 (0.058 W), U4 (0.058 W), and U7 (0.082 W) as compared to the other IC chips (as given in Table 3.1), due to which their temperature is found to be very low (close to ambient, 25–27°C); hence, these three IC chips do not take part in thermal interaction with the remaining four high-power IC chips (U1, U2, U5, U6). Their positions are fixed on the substrate board at 55 (U1)–24 (U2)–23(U4), respectively. The fixed positions are highlighted with gray in Figure 3.8. These are the original positions of the IC chips (U1, U6, and U7) on the SMPS board as shown in Figure 3.4. Therefore, now only 32 positions are available for arranging the other four IC chips on the board, and they can be arranged in 863040 possible ways (32P4). The IC chips U2, U4, and U5

![](img/12a934dab12830808d1d8af52616faa3_65_0.png)

FIGURE 3.8 Dimensions of the substrate board, showing the 35 positions for arranging the seven IC chips.

are at the top surface of the SMPS board, while the IC chips U1, U3, U6, and U7 are at the bottom surface of the board, as shown in Figure 3.1.

### 3.3.2.1 Substrate Board Design to Carry Out the Laminar Forced Convection Experiments

The substrate pieces hold the IC chips (there are 35 substrate pieces from 35 slots of the board) along with the assembly of the thermocouple and heater wires, as shown in Figure 3.7. Therefore, the seven IC chips can be accommodated in the seven positions on the substrate board and the left-out substrate pieces are used to fill the remaining 28 positions, as shown in Figure 3.9. The final substrate board on which the IC chips are mounted is fitted at the centre of the test section of the experimental facility (details
