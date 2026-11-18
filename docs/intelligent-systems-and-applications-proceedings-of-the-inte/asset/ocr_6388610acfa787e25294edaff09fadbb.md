procedure is triggered. At time t2, the overlay topology is optimized. In case (c) and case (d) the car A sends handoff message to the previous parent node (car B) after probing to car C. Consequently, car C would start to find a new parent node after receiving the handoff message, and car A is selected as the new parent node if there are no other cars closer to car B. Therefore, the overlay link is updated against car movement. The same concept in case (c) works in two dimension topology adaption. In Fig. 2, car B turns to different direction at the intersection. When car A detects the link condition with car B is worse than car C the topology adaption procedure is triggered. Therefore, car B could find a more appropriate car D.

![](bbox=[0.15, 0.25, 0.85, 0.39])

Fig. 2. Two dimension physical adaption

The hybrid overlay maintenance scheme against group isolation is demonstrated in Fig. 3, in which M3 and M4 suffer from overlay link breakage. The group is separated into three disjoint sets (M1, M2), (M3, M5) and (M4, M6, M7) due to the limitation of DSRC transmission range.

![](bbox=[0.15, 0.52, 0.85, 0.85])

Fig. 3. Hybrid overlay maintenance scheme