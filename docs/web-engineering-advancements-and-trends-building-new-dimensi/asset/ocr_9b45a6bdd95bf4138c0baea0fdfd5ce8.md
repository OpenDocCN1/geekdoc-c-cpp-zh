+   2. $WCm_{cr} \le WC_{cr}$, the negation for WCm_cr in equation (9) must be noted. It is to give penalty of not doing task within committed parameters, so ultimately because of the reason that some actions incompatible to the commitment must have occured.

+   3. Values of WCm_cr, WCm_CR, WCm_NC can be taken under any fixed range, but for uniformity, we can take it between 0 and 1.

Now, in the case of calculation of Comml, the commitment for each task-type can be given same weight. Because in this case, we aim at measuring the commitment of SPA towards assigned tasks either they are difficult or easy, but not the capacity of SPA in doing tasks, which depends on the difficulty-levels of task. So, the Comml of an agent can be defined as the simple arithmetic mean of the commitment indexes of agent for all task-types:

$CommI = \frac{1}{n} * \sum_{i=1}^{n} CommI_i, \quad (10)$

The values corresponding to $N_{cr}^k, N_{CR}^k, N_{NC}^k$ and $ND_{cr}^k, ND_{CR}^k, ND_{NC}^k$ are updated in the profiles after taking the services of selected SPA.

# 4.2.2 Measuring Reputation of Agent

RI measures the trustworthiness of agent in view of the other similar SRAs. RI is the measure of reputation of agent among other agent community. We have adapted the definition of reputation for information source presented in (Barber & Kim, 2001), for considered MAS based SWS composition system. It says that reputation is the amount of trust an SPA has created for itself through interactions with different SRAs.

The reputation of an agent can be calculated using a mechanism of maintaining a separate Reputation Table (RT) by SRAs in their service profile, which has reputation indexes of SPAs from their view. The Reputation Table (RT) is a

data structure which is maintained by the SRA and holds reputation indexes of all those SPAs from which the given SRA has used services in past, for all those task-types for which services were used. It must be noted that the reputation of an agent can be different for different task-types from the view of same SRA. Each entry in the proposed RT for requester agent R contains following elements:

+   i. The Service Provider Agent/Task-type identifier ((P, T)).
+   ii. The reputation index from requester agent R for the provider agent P for task type T ($RI_{R-(P,T)}$).

Now the given SRA may not equally consider the reputation feedback from all the similar SRAs. The reputation feedback from some of the SRAs may be much affecting or reliable for the given SRA than the other ones. So, the overall RI of SPA for the required task-type will be the weighted arithmetic mean of the reputation indexes for the required task-type from all the SRAs including the given SRA itself.

$RI = \frac{\sum_{i=1}^{n} RI_i * WR_i}{\sum_{i=1}^{n} WR_i}, \quad Where \quad 0 \le RI_i \le 1 \quad (11)$

Where, RI is the reputation index from any service requester agent R, for the concerned SPA for required task-type and WR, is the reputation weight given by the SRA to the reputation feedback of R. One of definition for WR, can be as follow:

$WR_i = \begin{cases} = 1 & \text{If } R_i \text{ is the given reference SRA} \\ > 0 \le 1 & \text{If } R_i \text{ is any other SRA} \end{cases} \quad (12)$

The provision is also there to update the RI of selected SPA in its local RT after using its services,