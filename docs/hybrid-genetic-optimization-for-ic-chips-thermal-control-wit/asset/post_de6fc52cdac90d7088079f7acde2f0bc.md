
![](img/12a934dab12830808d1d8af52616faa3_74_0.png)

FIGURE 3.21 Pictorial view of the multimeter.

connected to the IC chips and another end is connected to the DAQ. The DAQ is connected to the computer for storing the data through the RS485 serial communication port (SCP).

### 3.4.1.4 Digital Multimeter

A digital multimeter (Make: HTC DM97), as shown in Figure 3.21, is used to verify the readings obtained with the DC power source. The multimeter is connected in series and parallel with the heater for the current and voltage measurement, respectively. It has a voltage and current resolution of 0.1 mV and 0.1 μA, respectively.

### 3.4.1.5 Kapton Tape

The Kapton tape, as shown in Figure 3.14, is used to cover the slots on the periphery of the original substrate board and to prevent the air from entering into the slots. This removes eddies formation to enhance the thermal performance of the IC chips.

## 3.5 EXPERIMENTAL METHODOLOGY

The methodology for the experimental analysis on seven IC chips positioned at different places on a substrate board and supplied with non-uniform heat fluxes is detailed further. The experiments are carried out in two phases; phase I deals with the laminar forced convection steady-state heat transfer analysis from the IC chips for different substrate board orientations (explained under Section 3.5.1), and phase II deals with transient analysis on phase change material-filled mini-channels under the natural convection heat transfer mode (explained under Section 3.5.2). The experimental test rig is shown in Figure 3.22.

![](img/12a934dab12830808d1d8af52616faa3_75_0.png)

FIGURE 3.22 Experimental facility used for the present study.

### 3.5.1 Procedure for Conducting Laminar Forced Convection Steady-State Experiments

The procedure for conducting the laminar forced convection steady-state experiments is explained as follows:

- 1. Initially, the test section (substrate board with IC chips) is supplied with uniform air velocity (through the axial flow unit of the wind tunnel) to maintain the constant domain temperature, i.e. very close to the ambient (25–30°C).
- 2. The required heat input to the IC chips is set by switching ON the DC power source and by adjusting the required voltage and current.
- 3. The scanning of the temperature logger is initiated through the SCP and then the temperature of the IC chips from each thermocouple is stored in the computer after reaching the steady-state condition (there should not have been a temperature variation of more than ±0.1°C). The voltage and current from the DC power source are also recorded.
- 4. The temperature excess (temperature difference between the IC chip and the ambient) for each IC chip is then calculated using Equation 3.1.

$$T_{excess} = T_{ic} - T_{\infty}$$ (3.1)

- 5. The conduction heat loss from the IC chips to the substrate board, insulation heat loss, and the radiation heat loss from the IC chips to the ambient are calculated using Equations 3.3–3.5, respectively, given under Section 3.6.1.
- 6. The contribution of convection (leading to the cooling of IC chips) is then evaluated using Equations 3.6 and 3.7, respectively given under Section 3.6.1. A comparison is then made for all the seven IC chips.
- 7. The non-dimensional numbers affecting the laminar forced convection heat transfer for the IC chips are then evaluated using Equations 3.8 and 3.9, respectively, given under Section 3.6.1.
- 8. Steps 1–7 are repeated for different substrate board orientations (0° (horizontal), 30°, 60°, and 90° (vertical)), for different air velocities (4.5 m/s and 8 m/s), and for different input heat fluxes to the IC chips as mentioned in Table 3.4.

### TABLE 3.4 Specifications of the IC Chips With Their Input Heat Fluxes under Laminar Forced Convection

| IC Chip | Dimensions (l x w x t), cm | Heat flux (q), W/cm² |
|---|---|---|
| U1 | 1.045 x 0.76 x 0.265 | 2.518 |
| U2 | 0.5 x 0.4 x 0.175 | 5.46 |
| U3 | 1.016 x 0.762 x 0.355 | 1.9375 |
| U4 | 1.016 x 0.762 x 0.355 | 1.9375 |
| U5 | 1.05 x 0.76 x 0.265 | 2.005 |
| U6 | 0.5 x 0.4 x 0.175 | 4.15 |
| U7 | 1.965 x 0.65 x 0.343 | 1.1743 |
| Test section | 200 x 60 x 60 | NA |
| Original substrate board | 15.24 x 10.16 x 0.6 | NA |
| Extended substrate board | 25.24 x 20.16 x 0.6 | NA |

### 3.5.2 Procedure for Conducting Transient Experiments on the Phase Change Material-Filled Mini-Channels under the Natural Convection

The procedure for conducting the transient experiments on PCM-filled mini-channels under the natural convection heat transfer mode is explained next.

- 1. The final assembly of the PCM-filled mini-channels (as shown in Figure 3.14) is kept inside the test section with a horizontal substrate board. All the experiments for the PCM-filled mini-channels are conducted only for the horizontal board.
- 2. The IC chips are supplied with four different cases of volumetric heat generation (leading to non-uniform heat fluxes) as mentioned in Table 3.5 (Mathew and Hotta (2021b)).
- 3. Transient experiments are then conducted using the mini-channels with and without the PCM.
- 4. The experiments are conducted for two set point parameters (SPPs); the first parameter is the time taken by the IC chips to reach the set point temperature (SPT) less than 100°C without the PCM-based mini-channels (WPMC), and the second parameter is the time taken by the PCM to reach the 90% melting (SPMC) so that liquid PCM does not flow outside the channel, as the channels are open at both the ends.
- 5. The IC chips are placed beside the PCM-filled mini-channels and it is observed that the left PCM-based mini-channel (LPMC) reaches 90% melting faster. Therefore, the power supply to the IC chips U1, U3, U4, and U5 are cut off, and the power supply to the remaining IC chips (U2, U6, and U7) is kept ON till the PCM in the right PCM-based mini-channel (RPMC) reaches 90% melting.

### TABLE 3.5 Variable Heat Inputs to the IC Chips for the PCM Filled Mini-Channel Cases

| IC chips | Case 1 (1 x 10^5, W/m^2) | Case 2 (0.8 x 10^5, W/m^2) | Case 3 (0.6 x 10^5, W/m^2) | Case 4 (0.4 x 10^5, W/m^2) |
|---|---|---|---|---|
| U1 | 2.1 | 1.68 | 1.26 | 0.84 |
| U2 | 0.35 | 0.28 | 0.21 | 0.14 |
| U3 | 2.75 | 2.2 | 1.65 | 1.1 |
| U4 | 2.75 | 2.2 | 1.65 | 1.1 |
| U5 | 2.11 | 1.69 | 1.27 | 0.85 |
| U6 | 0.35 | 0.28 | 0.21 | 0.14 |
| U7 | 4.38 | 3.5 | 2.63 | 1.75 |

- 6. The temperatures of the IC chips, mini-channels, and PCM from the temperature logger are then recorded on the computer.
- 7. The conduction heat loss from the IC chips to the substrate board, IC chips to the mini-channel, insulation heat loss from the IC chips, and the radiation heat loss from the IC chips to the ambient are calculated using Equations 3.11–3.14, respectively, given under Section 3.6.2.
- 8. The contribution of convection (leading to the cooling of IC chips) is then evaluated using Equations 3.15 and 3.16, respectively, given under Section 3.6.2. A comparison is also made for all seven IC chips.
- 9. The non-dimensional numbers affecting the natural convection heat transfer for the IC chips are then evaluated using Equations 3.17 and 3.18, respectively, given under Section 3.6.2.
- 10. The steps 1–8 are then repeated for the different mini-channel cases.

## 3.6 EXPERIMENTAL CALCULATIONS

The following assumptions are considered for performing the calculations for the present experimental analysis:

- 1. The entire unit of the wind tunnel is made of wood and is considered to be adiabatic.
- 2. As the substrate board is longer (200 mm) than its thickness (6 mm), hence, the conduction losses across its depth are significant and the losses along its length are neglected.
- 3. The IC chips (aluminium) are assumed to be isothermal, as the chip sizes are very small and, hence, the temperature difference at various chip locations is negligible.
- 4. Uniform melting of the PCM inside the mini-channels is considered neglecting the volume variation due to the PCM melting under the natural convection.
- 5. The transient experiments on the PCM-based mini-channels under the natural convection are conducted by keeping the test plate at the centre of the wind tunnel test section. As for the test section and the IC chips,
