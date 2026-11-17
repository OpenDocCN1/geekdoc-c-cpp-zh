
This is a constraint satisfaction problem for \( C_{Obligate} \) with inviolable constraints for \( C_{Forbidden} \). Proportionality can be conducted by running, if needed, an optimization procedure on \( C_{Obligate} \) after permission is received over the space of possible responses (from none, to weapon selection, to firing pattern, to aiming, etc.). This provides for proportionality by striving to minimize collateral damage when given appropriate target discrimination certainty. If the potential target remains below the certainty threshold and is thus ineligible for engagement, the system can invoke specific behavioral tactics to increase the certainty of discrimination. This can be coupled with appropriate behavioral representations within the ethical behavioral controller, which is discussed next.

## 10.2 ETHICAL BEHAVIORAL CONTROL

Although the ethical governor monitors the final output of the controller and strives to ensure that it is ethical, it would be a good idea to try and ensure that any behavior produced in the first place by the autonomous system is ethical and abides by the LOW and ROE. This ethical behavioral control approach strives to directly ingrain ethics at the behavioral level, with less reliance on deliberate monitoring to govern overt behavior.

Martins observes that information processing and schema theories can be used to advantage for teaching soldiers new ethical skills consistent with the use of ROE [Martins 94]. The intent of this training is to “develop adequate schemas and modify their current schemas for better understanding” vis-à-vis ethical issues. While the focus of Martins’ discussion is on memory organization, it would seem extendible to behavioral modification as well. His key emphasis is that correctly training (or in our case correctly engineering) the behavior is an effective way to ensure compliance with the requisite ethical standards.

The differences between the ethical governor just described and that of the ethical behavioral approach is captured to a degree by contrasting what Martins refers to as a legislative model based on constraints and obligations (analogous to the governor) and a training model that is based on behavioral performance (analogous to ethical behavioral control). Figure 10.5 summarizes these differences.

| LEGISLATIVE MODEL | TRAINING MODEL |
| :--- | :--- |
| EXTERNAL RULES | INTERNAL PRINCIPLES |
| WRITTEN TEXTS | MEMORY AND JUDGMENT |
| MANY RULES | SINGLE SCHEMA |
| INTERPRETIVE SKILLS | PRACTICAL APPLICATION |
| ADVISERS AND COUNSELORS | PERSONAL EXPERIENCE |
| ENFORCEMENT AND PUNISHMENT | TRAINING AND EVALUATION |
| TAILORING FOR MISSION | FORMATTED SUPPLEMENTS |
| LEISURELY ENVIRONMENT | FOG OF WAR |

FIGURE 10.5 Models for implementing ROE for soldiers (after [Martins 94]).

In the training model, internalized principles are inculcated rather than external text (rules), with the behavioral goal of infusing a soldier’s initiative with restraint. He specifically advocates the RAMP standing rules of force for the individual soldier as the basis for this training. These simplified ROE were first introduced in Chapter 7, but are reproduced here as the underlying prescription that ethical system behaviors should adhere to:

- Return-fire-with-Aimed-Fire. Return force with force. You always have the right to repel hostile actions with necessary force.
- Anticipate Attack. Use force if, but only if, you see clear indicators of hostile intent.
- Measure the amount of force that you use, if time and circumstances permit. Use only the amount of force necessary to protect lives and accomplish the mission.
- Protect with deadly force only human life, and property designated by your commander. Stop short of deadly force when protecting other property.

The ethical behavioral control approach will by design infuse all of the agent's behaviors capable of producing lethal force in the autonomous system with these four underlying principles, adding appropriate modifications for addressing the autonomous system's lesser (or null) requirement for self-defense, typically with additional discrimination requirements. According to Martins, "RAMP is a single schema that once effectively assimilated by soldiers through training can avoid the disadvantages of the present "legislative" approach to ROE." Figure 10.6 shows this functional process for the human soldier. It clarifies the internalization of military necessity, proportionality, and to a lesser degree discrimination and the Principle of Double Effect.

![](img/f05d4c716de67fe084e294c1638bb313_155_0.png)

FIGURE 10.6 Functional use of RAMP (after [Martins 94]).

While this process model as shown will not be used directly in the autonomous system architecture, it does highlight the ways in which behaviors can incorporate ethical conformance to the ROE and LOW at a level much closer to its behavioral source. Also note that the decision to include behavioral ethical control is fully compatible with the ethical governor previously described.

Ideally for the specific behaviors embodied in the behavioral ethical controller, the following condition should hold as a design goal:

$P_{lethal} = P_{!ethical}$

that is, that the entire set of overt lethal responses that the system is capable of producing are all ethical. Unethical lethal behavior, by design, should not be produced by the system (i.e., it is constrained by the design of the behaviors). To accomplish this, each individual behavior \(\beta_i\) is designed to only produce \(P_{lethal-ethical}\) given stimuli \(s_i\). This, however, does not guarantee that the overt behavior produced \(\rho\) is ethical, as it does not consider the interactions that may occur between behaviors within the coordination function C. For arbitration action selection or other competitive coordination strategies [Arkin 98], where only one response is selected for output from all active behaviors, the results are intuitively ethical, as each individual behavior's output is ethical.

The sequencing effects over time among various behavioral responses remain unstudied, however, as is also the case for cooperative coordination methods where more than one behavior may be expressed at a given time. An analysis regarding the impact on the production of ethical behavior due to various implementations of the coordination function is left for future work. Remember, however, that the behavioral governor will also further inspect \(\rho\) for permissibility as described in the previous section.

Restating, the ethical behavioral control design moves the responsibility for ethical behavior from managing it at the overt level \(\rho\) to each individual behavior's (\(\beta_i\)) response (\(r_i\)), where for all behaviors \(\beta(S) \to R\), with \(s_i \in S\):

```
{∀ sᵢ | βᵢ(sᵢ) → (rᵢ ∈ Rᵢ_lethal)}
```

Thus, an unethical response is deliberately designed not to be produced at the individual behavioral level in the first place, even prior to coordination with other behaviors. Figure 10.7 illustrates this for multiple behaviors, where only the topmost behavior is capable of lethal force.

Behaviors can be recursively composed from other behaviors and sequenced over time. This gives rise to behavioral assemblages, which can be represented and treated in the same manner as simpler behaviors [Arkin 98]. An example assemblage for a lethal behavior that is composed of three more primitive behaviors (each of which may also be assemblages) is shown in Figure 10.8.

![](img/f05d4c716de67fe084e294c1638bb313_156_0.png)

FIGURE 10.7 Ethical behavioral control. Only the topmost behavior (4) involves lethality (thus behaviors 1-3 by definition yield permissible responses). Because the output of this behavior by design is ethical, the overall overt response, which is only comprised of permissible behaviors, is also permissible at any given time for an arbitration coordinator function. Coordinated sequences over time remain to be evaluated.
