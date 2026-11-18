The optimization toolbox in MATLAB 2015a is used to execute the GA until the convergence has reached. This gives the minimum of the non-dimensional maximum temperature excess among the 863,040 configurations. The population size considered for the present study is 51 and the crossover function is 0.8.

# 5.5.3 Combination of ANN and GA

The optimal ANN network obtained in Section 5.5.1 is then deployed to GA. The GA is executed until the convergence criteria have reached and given the optimal solution after 51 generations. The fitness value, \(\theta\) obtained from the GA is 0.00444798, as shown in Figure 5.13. The corresponding \(\lambda\) value for this is 1.68806. The effect of generations on the fitness value of the optimal configuration is also studied and it is seen that increasing the number of generations has a negligible effect on the maximum temperature of the IC chips. The flowchart for this optimization methodology is already given in Figure 4.11.

The non-dimensional maximum temperature excess, \(\theta\) of the configuration is then converted into the maximum temperature using the expression given under the nomenclature section. The maximum temperature is found to be 76.92°C and the optimal configuration (\(\lambda = 1.68806\)) is

![](bbox=[0.15, 0.56, 0.85, 0.86])

FIGURE 5.13 Fitness value of the optimal configuration using GA.