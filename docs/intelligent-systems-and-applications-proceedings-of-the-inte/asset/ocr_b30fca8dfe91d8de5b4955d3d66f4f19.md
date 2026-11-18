# 4.1 Simulation results

Parameters were then simulated for four methods. For the proposed method, the parameters were set to upper threshold = 90% and lower threshold = 30%. For the ECTC algorithm parameter, the required resources were randomly set from 10% to 100%. For the Single threshold; the parameter was set to a threshold of 90%. No parameter was set for the traditional method because energy consumption was not considered. Three experiments were performed to analyze energy consumption, execution time, and SLA Violations.

# Table 3. The parameters of each method

| Method | Parameters |
| :--- | :--- |
| Proposed | Thresh = {90%, 30%} |
| Traditional | n/a |
| ECTC | Resource usage of tasks = {10%, 100%} |
| Single Threshold | Threshold = 90% |

# 4.2 Power consumption test

The first experiment measured the total energy consumed by the system in terms of kilowatt-hours. This experiment is important because it confirms that the proposed method effectively reduces energy consumption. In Fig. 2, the X-axis represents workload, and the Y-axis represents the energy consumption of the system, in units of kilowatt hours. The proposed method is indicated by the square, the ECTC method is indicated by the X, the single threshold is indicated by the diamond, and the traditional method is indicated by the triangle. The figure clearly shows that the proposed method is the most energy-efficient of the four methods. Specifically, energy consumption is 1.1 times better than that of the ECTC method, 1.9 times better than that of the single threshold method, and 3.5 times better than that of the traditional method. This experiment therefore verifies that the proposed method effectively saves energy. As the workload increases, energy savings increase.

![](bbox=[0.17, 0.66, 0.81, 0.86])

# Fig. 2. Power consumption test