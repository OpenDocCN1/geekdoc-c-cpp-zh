The results of the defuzzification process are the real crisp outputs. The motor encoder speeds in our project can be derived or calculated in two different ways: the off-line and the on-line methods. The so-called off-line method is to build a lookup table before the project runs. In the lookup table, each crisp control output can be uniquely determined based on the current input error and error rate pair. The online method is to calculate the control output in real time based on the current error inputs and the control output in terms of the COG equation.

In this project, we try to use the off-line method to calculate a lookup table to simplify this defuzzification process to obtain the control outputs.

In order to apply these control rules and defuzzification processes in our project, we need to convert them to the C codes with the help of an if selection structure.

# ## 10.5.4 Apply the Fuzzy Logic Controller to the DC Motor Control System

To use the lookup table to get the desired control output, the if selection structure should be used to divide the input errors and the output controls into the different ranges. Based on the different ranges, the control output can be determined from the lookup table. The control outputs in the lookup table are crisp variables.

It can be found from Table 10.23 that the control output PWM value is grouped based on its peak values, not the ranges, and these peak values are corresponded to the $U_i$ values in the COG equation shown above since this is required by the COG method.

Based on control rules shown in Figure 10.54, an input-output relationship table can be developed and shown in Table 10.24. This table can be considered to be a 2-D matrix, and each intersection cell is the control output PWM or pwm(i, j).

| Input Velocity Error | < -300 | -300 ~ -100 | -100 ~ 100 | 100 ~ 300 | > 300 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| MF | LN | SN | ZE | SP | LP |
| Input Error Rate | < -100 | -100 ~ -50 | -50 ~ 50 | 50 ~ 100 | > 100 |
| MF | LN | SN | ZE | SP | LP |
| Output Velocity | -1500 | -1000 | 0 | 1000 | 1500 |
| MF | LN | SN | ZE | SP | LP |

| \e De | LN | SN | ZE | SP | LP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LN | LP | LP | SP | SP | ZE |
| SN | LP | SP | SP | ZE | SN |
| ZE | LP | SP | ZE | SN | LN |
| SP | LP | SP | SN | SN | LN |
| LP | ZE | SN | LN | SN | LN |