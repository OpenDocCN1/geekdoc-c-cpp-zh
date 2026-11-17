of interaction with the other main components of deliberation (although it can request replanning) and it can be deployed in an otherwise purely reactive architecture if desired.

The term governor is inspired by Watt's invention of the mechanical governor for the steam engine, a device that was intended to ensure that the mechanism behaved safely and within predefined bounds of performance. As the reactive component of a behavioral architecture is in essence a behavioral engine intended for robotic performance, the same notion applies, where here the performance bounds are ethical ones. Figure 10.2 illustrates this design and its relationship to Watt's original concept.

Recall that the overt robotic response \(\rho = C(G * B(S_k))\) is the behavioral response of the agent to a given situation \(S_k\). To ensure an ethical response, the following must hold:

\((\forall \rho \mid \rho \notin P_{k-ethical})\)

Formally, the role of the governor is to ensure that an overt lethal response \(\rho_{lethal-ij}\) for a given situation is ethical, by confirming that it is either within the response set \(P_{k-ethical}\) or is prevented from being executed by mapping an unethical \(\rho_{lethal-ij}\) onto the null response \(\mathbf{o}\) (i.e., ensuring that it is ethically permissible). If the ethical governor needs to intervene, it must send a notification to the deliberative system in order to permit replanning at either a tactical or mission level as appropriate, and to advise the operator of a potential ethical infraction of a constraint or constraints \(c_k\) in the ethical constraint set \(C\).

Each constraint \(c_k \in C\) specified must have at least the following data fields:

+   1. Logical form: Ideally, as derived from deontic logic (Chapter 7). Horthy's Deontic Logic is one candidate of choice for this, possibly using tools and techniques from [Bringsjord et al. 06] or [Wiegel et al. 05].

+   2. Textual descriptions: Both a high-level and detailed description for use by the Responsibility Advisor.

+   3. Active status flag: Allowing for mission-relevant ROE to be defined within an existing set of constraints, and to designate operator overrides (Chapter 10).