
CI = \frac{\sum_{i=1}^n CI_i * WD_i}{\sum_{i=1}^n WD_i} \quad \text{where } 0 \le CI \le 1 \quad (4)

**Intention** of an agent tells about the set of plan for the goal it has committed to achieve. Tweedale et al. (2007) have defined intention as “Intention is desire with commitment”. So, intention can be defined as the combination of desire and commitment, where desire tells about the internal mental state of the agent, while the commitment tells about the external public state of agent, which even can be written beforehand as an agreement or contract. So, the II of an agent can be calculated as:

II = DI * CommI , \quad \text{where } 0 \le DI \le 1, \quad 0 \le CommI \le 1 \quad (5)

Where, DI is the Desire Index, representing a value which is measure of the performance of the agent for its desired tasks and CommI is the Commitment Index, representing a value which is measure of the commitment of the agent towards accepted work.

**Desire** of an agent defines the state of the art that needs to be accomplished. It differs from the intention in the point that, desire defines the motivation towards the work, while intention may be seen as an agent’s immediate commitment to implementing an action, as is also clear from equation (5) (Pechoucek, 2003). So, if an agent has desire for a task, then ideally it should perform well for that task. Hence, measuring the past-performance of an agent for the tasks presently desired by it can be good measure of its honesty towards its desire. From this, SRA can properly judge, how reference SRA will react for its present desires. We have incorporated a parameter, Performance-to-Desire (PD), which can be defined as the measure of the performance of an agent for the tasks for which it has shown desire. We will consider this concept of desire for different task-types. Now, if an agent has published its profile for a task of particular domain (like trip planning), then it is obvious that it is desirous of doing tasks of that domain, but may not be of all types. Also, the desired task-types of agent may vary with time. So, the list of desired tasks has to be checked by SRA for each request. This information can be maintained in the published profile of the SPA. Now, let at the time of request, the desire-list of task-types for SPA is \(DT_1, DT_2 ... DT_a\), where \((DT_1, DT_2 ... DT_a) \subseteq (T_1, T_2 ... T_n)\) and T be the requested task-type. Then, the DI of an agent can be calculated as the combination of PD of agent for \((DT_1, DT_2 ... DT_a)\) and PD for T. It must be noted that, IoS for this reference SPA will be calculated only if \(T_i \in (DT_1, DT_2 ... DT_a)\). So, using the concepts as described in the calculation of CI, the PD for desired task-type DTk can be calculated as below:

Let PD1, PD2 ... PDb be the Performance-to-Desire values of agent for task-types DT1, DT2 ... DTb respectively. \(ND_C^k, ND_{CR}^k, ND_{NC}^k\) be the number of tasks completed successfully with committed parameters, completed successfully with relaxed parameters, and not completed respectively, out of total ND tasks of task-type DTk, where k = 1, 2 ... d. These parameters can be maintained in the ontological service-profiles of agents. WDS_C, WDS_CR, WDS_NC be the performance-to-desire weights given to the tasks completed successfully, completed successfully but with relaxed parameters, and not completed respectively, for the tasks which are presently desired by agent. Then, PDk can be given as:

PD_i = \frac{WD_{C_i} * ND_{C_i}^k + WD_{CR_i} * ND_{CR_i}^k - WD_{NC_i} * ND_{NC_i}^k}{(WD_{C_i} + WD_{CR_i} + WD_{NC_i}) * ND^k} \quad (6)

And following relations should hold:

- 1. \(ND^k = ND_C^k + ND_{CR}^k + ND_{NC}^k\)
- 2. \( ND^1 = ND^2 = ... = ND^d = 100 \), as equation (6) will take percentage-values for \( ND_{Cr}^k, ND_{CR}^k, ND_{NC}^k \) out of total ND tasks.
- 3. \( 0 \le PD_i \le 1 \), as equation (6) has value normalized by \( (WD_{Sc} + WD_{Cr} + WD_{NC}) * ND^k \).
- 4. \( WD_{Sc} > WD_{Sr} \), this will cause greater weight to the task which is completed successfully within committed parameters than the tasks completed successfully but with relaxed parameters.
- 5. \( WD_{Sc} > WD_{Sr} \), as is clear from equation (6) that \( WD_{Sc} \) is causing the negative effect on the PD of agent, but this relation will cause an extra penalty over the agent for not completing the committed task.
- 6. Values of \( WD_{Sc}, WD_{CR}, WD_{NC} \) can be taken under any fixed range, but for uniformity, we can take it between 0 and 1.
- 7. \( WD_{Sc} = WC_{Cr}, WD_{CR} < WC_{CR}, WD_{NC} > WC_{NC} \) this will work as an extra penalty for not performing the task within parameters and not completing the task, even though agent shows the desire for it.

As in the case of CI calculation, all desired task-types can not be given equal weights in judging the PD of agent. So, overall PD will be the weighted mean of individual Performance-to-Desire values (9) for each desired task-types. If WDsD1, WDsD2 ... WDsDn be the difficulty weights (their value can be in any fixed range, but for uniformity, we can take it between 0 and 1) for task-types DT1, DT2 ... DTn respectively, then overall PD of agent can be given by the weighted arithmetic mean of Performance-to-Desire values of agent for these task-types:

\( PD = \frac{\sum_{i=1}^{n} PD_i * WDsD_i}{\sum_{i=1}^{n} WDsD_i} \) (7)

where \( 0 \le PD \le 1 \)

Now, if PD be the Performance-to-Desire for requested task-type Tn, which can be calculated using equation (6), then DI of agent should hold following inequalities:

\( DI \propto PD \text{ and } DI \propto PD_r \)

So, DI will be:

\( DI = PD * PD_r \) (8)

Commitment of an agent leads it to make plans for its action, based on its intention. It is a conduct-controlling characteristic of agent, which says that if an agent is committed to do something, then it should not consider the actions which are incompatible with so doing (Tweedale et.al., 2007). So, commitment of an agent can be judged from the point that how much of its past actions were compatible with its commitments and how much were incompatible. Hence, the CommI_i of an agent for task-type Tk can be given as:

\( CommI_i = \frac{WCm_{C_i} * N^k_{C_i} - WCm_{Cr} * N^k_{Cr} - WCm_{Nc} * N^k_{Nc}}{(WCm_{C_i} + WCm_{Cr} + WCm_{Nc}) * N^k} \) (9)

Where, CommI_1, CommI_2 ... CommI_n are the Commitment Indexes of agent for task-types T1, T2 ... Tn respectively. WCm_C, WCm_Cr, WCm_Nc are the commitment-weights given to the tasks completed successfully, completed successfully but with relaxed parameters, and not completed respectively out of the total tasks which have been committed by the agent.

In addition to the relations shown in calculation of CI, which can be applicable here, following relations should also hold:

- 1. \( WCm_C = WC_C, WCm_{Nc} > WC_{Nc} \), to give the penalty of not completing the committed task, as this occurred because the actions incompatible to the commitment must have occurred.
- 2. \( WCm_{cr} \le WC_{cr} \), the negation for WCm_cr in equation (9) must be noted. It is to give penalty of not doing task within committed parameters, so ultimately because of the reason that some actions incompatible to the commitment must have occurred.
- 3. Values of WCm_cr, WCm_CR, WCm_NC can be taken under any fixed range, but for uniformity, we can take it between 0 and 1.

Now, in the case of calculation of CommI, the commitment for each task-type can be given same weight. Because in this case, we aim at measuring the commitment of SPA towards assigned tasks either they are difficult or easy, but not the capacity of SPA in doing tasks, which depends on the difficulty-levels of task. So, the CommI of an agent can be defined as the simple arithmetic mean of the commitment indexes of agent for all task-types:

$CommI = \frac{1}{n} * \sum_{i=1}^{n} CommI_i, \quad (10)$

The values corresponding to $N_{cr}^k, N_{CR}^k, N_{NC}^k$ and $ND_{cr}^k, ND_{CR}^k, ND_{NC}^k$ are updated in the profiles after taking the services of selected SPA.

## 4.2.2 Measuring Reputation of Agent

RI measures the trustworthiness of agent in view of the other similar SRAs. RI is the measure of reputation of agent among other agent community. We have adapted the definition of reputation for information source presented in (Barber & Kim, 2001), for considered MAS based SWS composition system. It says that reputation is the amount of trust an SPA has created for itself through interactions with different SRAs.

The reputation of an agent can be calculated using a mechanism of maintaining a separate Reputation Table (RT) by SRAs in their service profile, which has reputation indexes of SPAs from their view. The Reputation Table (RT) is a data structure which is maintained by the SRA and holds reputation indexes of all those SPAs from which the given SRA has used services in past, for all those task-types for which services were used. It must be noted that the reputation of an agent can be different for different task-types from the view of same SRA. Each entry in the proposed RT for requester agent R contains following elements:

- i. The Service Provider Agent/Task-type identifier ((P, T)).
- ii. The reputation index from requester agent R for the provider agent P for task type T ($RI_{R-(P,T)}$).

Now the given SRA may not equally consider the reputation feedback from all the similar SRAs. The reputation feedback from some of the SRAs may be much affecting or reliable for the given SRA than the other ones. So, the overall RI of SPA for the required task-type will be the weighted arithmetic mean of the reputation indexes for the required task-type from all the SRAs including the given SRA itself.

$RI = \frac{\sum_{i=1}^{n} RI_i * WR_i}{\sum_{i=1}^{n} WR_i}, \quad Where \quad 0 \le RI_i \le 1 \quad (11)$

Where, RI is the reputation index from any service requester agent R, for the concerned SPA for required task-type and WR_i is the reputation weight given by the SRA to the reputation feedback of R. One of definition for WR_i can be as follow:

$WR_i = \begin{cases} = 1 & \text{If } R_i \text{ is the given reference SRA} \\ > 0 \le 1 & \text{If } R_i \text{ is any other SRA} \end{cases} \quad (12)$

The provision is also there to update the RI of selected SPA in its local RT after using its services,
