
The solution consists of two separate steps:

- 1. An offline preparation before the deployment of the system, involves the construction of a Buchi automaton for the given linear temporal logic mission and its product P with the transition system. The offline algorithm assigns two Boolean indicators to each transition of the product which indicate whether the transition induces a progress to a sub-goal, i.e., a surveyed state of the transition system and both a surveyed state and an accepting state of the product, respectively.

- 2. An online feedback algorithm determines the next state to be visited by the UAV is iteratively run. In each iteration, attractions of the states of P are computed.

## 5.6.4 Probabilistic weather forecasting

Weather conditions such as thunderstorms, icing, turbulence and wind have great influence on UAV safety and mission success. It is therefore important to incorporate weather forecasting into path planning. The recent development in numerical weather prediction makes possible the high-resolution ensemble forecasting. In ensemble forecasting, different weather models with model inputs, initial conditions and boundary conditions are being slightly changed for each run. Each single run contains a different number of ensemble members and generates a prediction spectrum. This allows to build an objective and stochastic weather forecast that supports statistical post-processing [54]. Based on this information, a probabilistic weather map can be constructed. With continuous ensemble forecasting updating at a rate of once per time unit, this analysis provides an online 4-D weather map. In the probabilistic 3-D weather map, the path can be optimally planned. The problem is defined as follows.

### Problem 181

Given a UAV in an area of operation described by non-uniform grids, each way-point is assigned with a probability of adverse weather that is updated periodically, find a path from start to destination with minimum cost on defined terms and meeting the constraints on mission failure risk. The cost function is defined as:

min (J = w_time T_time + w_wea W_wea) (5.53)

subject to: R_mission < R_critical, T_time < T_max (5.54)

where w_time, w_wea are the weighting factors on mission duration and weather condition respectively with: w_time + w_wea = 1, R_mission is the risk of the mission and R_critical is the critical risk level defined by users. T_time is the mission duration, T_max is the maximum mission duration allowed, and W_wea is the weather condition along the flight route.

Incremental search algorithm makes an assumption about the unknown space and finds a path with the least cost from its current location to the goal. When a new area is explored, the map information is updated and a new route is replanned if necessary. This process is repeated until the goal is reached or it turns out that goal cannot be reached (due to obstacles for instance). When the weather map is updated, the weather in cells close to the UAV is more certain than those in the grids far away from the UAV. In this sense, the weather uncertainty in grids is proportional to its distance to the UAV. When the uncertainties become larger, the weather condition can be regarded as unknown. Therefore, the weather map is not completely known.

The mission risk evaluation and management can be improved by integrating an uncertainty factor in path planning. The uncertainty factor for a grid denoted as \( U_{un}(X) \) can be defined as a Gaussian function:

\( U_{un}(X) = 1 - \exp \left( - \frac{(x - X_0)^2}{2\sigma^2} \right) \) (5.55)

where \(\sigma\) is an adjustable parameter, \(X_0\) is the UAV current location and \(X\) are the centers of the grids. Every time the weather forecasting is updated, this uncertainty factor is recalculated to obtain a new set of uncertainty so that the impact of adverse weather to mission success is also updated. The probability of adverse weather in each grid is then weighted by the uncertainty factor.

\( P_{ad-un} = P_{ad}(i)(1 - U_{un}(i)) \) (5.56)

where \( P_{ad-un} \) is the probability of adverse weather adjusted by the uncertainty factor, \( P_{ad}(i) \) is the probability of adverse weather in \( i^{th} \) grid, and \( U_{un}(i) \) is the probability of adverse weather adjusted by the uncertainty factor.

To evaluate the mission risk of a planned path, the probability of adverse weather in each grid cell needs to be converted to the probability of UAV failure as it traverses the cell. The **Weibull distribution** can be used to calculate the probability of failure. The inputs consist of the probability of adverse weather occurring in each cell along the path and the time that the UAV spends flying through each of the cells. In the study presented by [66], the Weibull scale factor is calculated as:

\( \alpha = \frac{\mu_{fail}}{\Gamma(1 + \frac{1}{\beta})} \) (5.57)

where \(\Gamma(.)\) is the Gamma function, \(\mu_{fail}\) is the average time to failure for the aircraft in each cell. Then a Weibull distribution can be established to calculate the probability of UAV failure.

## 5.7 CONCLUSION

Search, tracking and surveillance are very important in everyday life and vital in disasters. Search and tracking is the problem of searching for a mobile target and tracking it once it is found. Multiple UAVs, moving targets, constrained resources, and heterogeneous UAV capabilities can be considered. In surveillance tasks, complex sequences of behaviors plan generally consist of gathering as much information as possible given the constraints and communicating findings to human operators. Observers usually operate in unpredictable environments with rapidly changing information. They must decide what action to perform and how to coordinate with other observers almost instantaneously and be highly trained to react quickly. At the same time observers have limited resources and need to be strategic in deciding what course to follow, looking ahead at their remaining lifespan and fitting their objectives within this time-frame.

## Bibliography

- [1] Adamey, E.; Oguz, A. E.; Ozguner, U.: Collaborative Multi-MSA Multi-Target Tracking and Surveillance: a Divide and Conquer Method Using Region Allocation Trees, Journal of Intelligent and Robotic Systems, pp. 1-15, DOI 10.1007/s10846-017-0499-4, 2017.

- [2] Adams, S. M.; Friedland, C. J.: A Survey of Unmanned Aerial Vehicle (UAV) Usage for Imagery Collection in Disaster Research and Disaster Management, publisher not identified, 2011.

- [3] Aksaray, D.; Yazicioglu, A. Y.; Feron, E.; Mavris, D. N.: Message-Passing Strategy for Decentralized Connectivity Maintenance in Multi-agent Surveillance, AIAA Journal of Guidance, Control and Dynamics, vol. 38, pp. 542-555, 2015.

- [4] Anjum, S. S.; Noor, R. M.; Anisi, M. H.: Review on MANET Based Communication for Search and Rescue Operations, Wireless Personal Communications, 1-22, DOI 10.1007/s11277-015-3155-y, 2015.

- [5] Babel, L.: Curvature-constrained traveling salesman tours for aerial surveillance in scenarios with obstacles, European Journal of Operational Research, doi:10.1016/j.ejor.2017.03.067, 2017.

- [6] Balta, H.; Bedkowski, J.; Govindaraj, S.; Majek, K.; Musialik, P.; Serrano, D.; Alexis, K.; Siegwart, R.; De Cubber, G.: Integrated data management for a fleet of search and rescue robots, Journal of Field Robotics, vol. 34, pp. 539-582, 2017.

- [7] Banaszuk, A.; Fonoberov, V. A.; Frewen, T. A.; Kobilarov, M.; Mathew, G.; Mezic, I.; Surana, A.: Scalable approach to uncertainty quantification and robust design of interconnected dynamical systems, IFAC Annual Reviews in Control, vol. 35, pp. 77-98, 2011.

- [8] Baranzadeh, A.; Savkin, A. V.: A distributed control algorithm for area search by a multi-robot team, Robotica, pp. 1-21, DOI http://dx.doi.org/10.1017/S0263574716000229, 2016.

- [9] Bernardini, S.; Fox, M.; Long, D.; Bookless, J.: Autonomous Search and Tracking via Temporal Planning, In Proceedings of the Twenty-Third International Conference on Automated Planning and Scheduling, pp. 353-361, 2013.
