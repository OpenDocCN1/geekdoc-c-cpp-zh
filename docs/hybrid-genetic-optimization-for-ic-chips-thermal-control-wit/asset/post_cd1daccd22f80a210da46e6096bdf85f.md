
## 5.5 HYBRID OPTIMIZATION STRATEGY TO IDENTIFY THE OPTIMAL BOARD ORIENTATION AND OPTIMAL CONFIGURATION OF THE IC CHIPS

The method of determining the optimal configuration of the IC chips using the combined ANN-GA approach is already detailed under Section 4.5 of Chapter 4.

### 5.5.1 Artificial Neural Network

For the present study, the artificial neural network is developed using experimental data. The correlation proposed in Equation 5.5 using the experimental data is used to predict the maximum temperature for all the 836,040 configurations. Hence, in the present study, the neural network is trained for all the 836,040 configurations with λ as the input and θ_corr as the output to determine the optimal network. The neural network is trained using MATLAB® 2015a toolbox using 70% training data and 30% testing data. The network is also trained for different hidden layers with the number of neurons in each layer varying from 2 to 14. The performance of the neural network is based on three parameters: mean square error (MSE), mean relative error (MRE), and Regression coefficient (R²). The expressions for the same are given in Equations 4.8–4.10. It is found that the network with 6 neurons has the lowest value of MSE and MRE and the highest value of R²; hence, this is the optimal network. The neuron independence study of the network is given under Table 5.2. More details about the artificial neural network are already given under Section 4.5.1 in Chapter 4.

| No. of Neurons | MSE | MRE | R² |
| :--- | :--- | :--- | :--- |
| 2 | 3.68 x 10⁻⁹ | 0.010568 | 0.85445 |
| 4 | 2.25 x 10⁻⁹ | 0.009031 | 0.972606 |
| 6 | 2.20 x 10⁻⁹ | 0.010908 | 0.979944 |
| 8 | 1.00 x 10⁻⁹ | 0.008125 | 0.846711 |
| 10 | 1.56 x 10⁻⁹ | 0.019262 | 0.835659 |
| 12 | 4.28 x 10⁻⁹ | 0.010865 | 0.757064 |
| 14 | 2.49 x 10⁻⁹ | 0.007463 | 0.863114 |

After obtaining the optimal neural network, an error plot is plotted for the temperature data obtained from the ANN (θ_ANN) and the correlation (θ_corr) and is shown in Figure 5.12. Both the data agree well with an error band of 12% and thus confirm the accuracy of the network. The optimal network is then chosen to power the GA. The ANN output is then deployed to the GA to determine the global optimal configuration for the arrangement of seven asymmetric IC chips.

![](img/12a934dab12830808d1d8af52616faa3_119_0.png)

FIGURE 5.12 Parity plot showing the agreement between θ_corr and θ_ANN.

### 5.5.2 Genetic Algorithm

The details about the execution of the genetic algorithm are already explained under Section 4.5.2. For the present study, the optimal ANN network is employed to GA for the calculation of fitness function (objective function). The objective of GA is to minimize the non-dimensional maximum temperature, θ and is given in Equation 5.4.

```
minimize θ (5.4)
```

Subjected to 0.25103 ≤ λ ≤ 1.87025 and 1.1743 W/cm² ≤ q ≤ 5.46 W/cm².

The optimization toolbox in MATLAB 2015a is used to execute the GA until the convergence has reached. This gives the minimum of the non-dimensional maximum temperature excess among the 836,040 configurations. The population size considered for the present study is 51 and the crossover function is 0.8.

### 5.5.3 Combination of ANN and GA

The optimal ANN network obtained in Section 5.5.1 is then deployed to GA. The GA is executed until the convergence criteria have reached and given the optimal solution after 51 generations. The fitness value, θ obtained from the GA is 0.00444798, as shown in Figure 5.13. The corresponding λ value for this is 1.68806. The effect of generations on the fitness value of the optimal configuration is also studied and it is seen that increasing the number of generations has a negligible effect on the maximum temperature of the IC chips. The flowchart for this optimization methodology is already given in Figure 4.11.

The non-dimensional maximum temperature excess, θ of the configuration is then converted into the maximum temperature using the expression given under the nomenclature section. The maximum temperature is found to be 76.92°C and the optimal configuration (λ = 1.68806) is 71-75-55-24-61-11-23 for the IC chips U1, U2, U3, U4, U5, U6, and U7, respectively. This method of combining the ANN and GA is known as a hybrid optimization strategy. To validate the GA results, steady-state experiments are further conducted for the optimum configuration obtained from GA (λ = 1.68806) to evaluate the maximum temperature of the configuration. The Tmax obtained from the experimental analysis is 77.9°C, which agrees with the GA results with an error of 2.23%. The results suggest that the IC chips with maximum temperature and maximum heat flux must be placed at the extreme edge of the substrate board near to the outlet port, so that there will be negligible thermal interaction among the other IC chips and the configuration temperatures may not be affected. The temperature distribution of the seven IC chips is shown in Figure 5.14. This clearly shows that the IC chips are operated below the critical temperature (less than 100°C) and hence, their reliability and performance are enhanced.

![](img/12a934dab12830808d1d8af52616faa3_120_0.png)

FIGURE 5.13 Fitness value of the optimal configuration using GA.

![](img/12a934dab12830808d1d8af52616faa3_121_0.png)

FIGURE 5.14 Optimal configuration generated by GA, λ = 1.68806.

## 5.6 NUMERICAL INVESTIGATION FOR THE COOLING OF THE SEVEN ASYMMETRIC IC CHIPS UNDER THE LAMINAR FORCED CONVECTION

Steady-state numerical simulations are carried out on all the configurations for the arrangement of seven asymmetric IC chips as mentioned in Table 5.1 under the laminar forced convection heat transfer mode. The test section, substrate board, and IC chips are modeled as per the dimensions used for the experimental analysis. The materials taken for the IC chips are aluminum and the substrate board is Bakelite.

### 5.6.1 Computational Model with Governing Equations

The computational model used for the present numerical simulations (carried out using ANSYS Fluent V16.0) is shown in Figure 5.15.

![](img/12a934dab12830808d1d8af52616faa3_122_0.png)

FIGURE 5.15 Computational model used for the present numerical analysis.

Steady-state governing equations for the continuity, momentum, and energy are solved using the computational fluid dynamics (CFD) solver fluent (ANSYS FLUENT V16.0) and are mentioned in Equations 5.5–5.9. The 3D steady-state mass conservation equation (the continuity equation) is expressed as given in Equation 5.5.

```
\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} + \frac{\partial w}{\partial z} = 0
(5.5)
```

Although the air is compressible, its density variation is negligibly small and is assumed to be constant for the temperature range considered in the study.

The 3D steady-state momentum equation in an inertial reference frame is expressed as given in Equations 5.6–5.8. These are derived from Newton’s second law of motion and are described as momentum conservation equations for the fluid flow.

```
u \frac{\partial u}{\partial x} + v \frac{\partial u}{\partial y} + w \frac{\partial u}{\partial z} = - \frac{\partial p}{\partial x} + \mu \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} + \frac{\partial^2 u}{\partial z^2} \right) (5.6)
```

```
u \frac{\partial v}{\partial x} + v \frac{\partial v}{\partial y} + w \frac{\partial v}{\partial z} = - \frac{\partial p}{\partial y} + \mu \left( \frac{\partial^2 v}{\partial x^2} + \frac{\partial^2 v}{\partial y^2} + \frac{\partial^2 v}{\partial z^2} \right) (5.7)
```

```
u \frac{\partial w}{\partial x} + v \frac{\partial w}{\partial y} + w \frac{\partial w}{\partial z} = - \frac{\partial p}{\partial z} + \mu \left( \frac{\partial^2 w}{\partial x^2} + \frac{\partial^2 w}{\partial y^2} + \frac{\partial^2 w}{\partial z^2} \right) (5.8)
```

The 3D steady-state energy conservation equation applicable only for the IC chip domain is given in Equation 5.9.

```
u \frac{\partial T}{\partial x} + v \frac{\partial T}{\partial y} + w \frac{\partial T}{\partial z} = \alpha \left( \frac{\partial^2 T}{\partial x^2} + \frac{\partial^2 T}{\partial y^2} + \frac{\partial^2 T}{\partial z^2} \right) + Q_g (5.9)
```

### 5.6.2 Boundary Conditions

The boundary conditions applied to the computational model are expressed next. Inlet boundary condition:

At inlet (X = 0), T = T∞ = 303.15 K, u = 4.5 m/s and 8 m/s, v = w = 0

Outlet boundary condition: At outlet (X = L), P = P∞.

The lateral boundary condition of the test section is considered to be adiabatic,

```
\frac{\partial T}{\partial y} = \frac{\partial T}{\partial z} = 0
```

### 5.6.3 Mesh Independence Study

The selection of proper mesh plays a vital role in determining the final solution to the problem. Normally, for the numerical investigation, around 80% of the time is spent in determining the optimum mesh size for which the final solution doesn't vary with the number of nodes and elements. In the present study, the mesh independence study is carried out to minimize the error and to have a consistent solution. The optimum mesh element is
