N = j^2 + k^2 + jk (1)[11]

S/I = (√3M)^α / R (2)[11]

# 3 Proposed Method

We describe the design of radio resource reallocation, which explains how this design dynamic control over cellular network for implementing hotspots.

# 3.1 System Architecture

Radio Network Base (RNB) will demands for the information that Cellular Network update periodically and determines resource reallocation. Controller API, which acts as bridge between cellular (eNB) and RNB, sends the control message and cellular message, shown in fig. 4. RNB have four main functions below:

+   - Cellular Information: The main cellular information shows the current cellular message, including: Usage of RB, number of UE, assignment of frequency, etc.
+   - Hotspot Usage Record: Including the information of hotspots area, number of RB requested, number of reallocation, etc.
+   - Control Preferences: Operator make a decision according to information for reallocation.
+   - Interference Related Cell: The state of the same frequency of the hotspot's neighboring cluster cell before reallocation.

![](bbox=[0.24, 0.6, 0.8, 0.84])

Fig. 4: System Architecture