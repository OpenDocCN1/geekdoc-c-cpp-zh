
## Formalization for Ethical Control

IN ORDER TO PROVIDE a basis for the development of autonomous systems architectures capable of supporting ethical behavior regarding the application of lethality in war, we now consider the use of mathematical formalization as a means to express first the underlying flow of control in the architecture itself and then how an ethical component can effectively interact with that flow. This approach is derived from the formal methods used to describe behavior-based robotic control as discussed in [Arkin 98] and that has been used to provide direct architectural implementations for a broad range of autonomous systems, including military applications (e.g., [MacKenzie et al. 97, Balch and Arkin 98, Arkin et al. 99, Collins et al. 00, Wagner and Arkin 04]).

Mathematical methods can be used to describe the relationship between sensing and acting using a functional notation:

```
\beta(s) \to \mathbf{r}
```

where behavior $\beta$ when given stimulus $s$ yields response $\mathbf{r}$. In a purely reactive system, time is not an argument of $\beta$ as the behavioral response is instantaneous and independent of the time history of the system. Immediately below we address the formalisms that are used to capture the relationships within the autonomous system architecture design that supports ethical reasoning described in Chapters 9 and 10. The issues regarding specific representational choices for the ethical component are presented in Chapter 8.

## 6.1 FORMAL METHODS FOR DESCRIBING BEHAVIOR

We first review the use of formal methods for describing autonomous robotic performance. The material in this subsection is drawn largely from [Arkin 98] and adapted as required.

A robotic behavior can be expressed as a triple (S,R,β) where S denotes the domain of all interpretable stimuli, R denotes the range of possible responses, and β denotes the mapping β:S -> R.

### 6.1.1 Range of Responses: R

An understanding of the dimensionality of a robotic motor response is necessary in order to map the stimulus onto it. It will serve us well to factor the robot actuator response into two orthogonal components: strength and orientation.

- Strength: denotes the magnitude of the response, which may or may not be related to the strength of a given stimulus. For example, it may manifest itself in terms of speed or force. Indeed the strength may be entirely independent of the strength of the stimulus yet modulated by exogenous factors such as intention (what the robot’s internal goals are) and habituation or sensitization (how often the stimulus has been previously presented).

- Orientation: denotes the direction of action for the response (e.g., moving away from an aversive stimulus, moving toward an attractor, engaging a specific target). The realization of this directional component of the response requires knowledge of the robot’s kinematics.

The instantaneous response r, where r ∈ R can be expressed as an n-length vector representing the responses for each of the individual degrees of freedom (DOFs) for the robot. Weapons system targeting and firing are now to be considered within these DOFs, and considered to also have components of strength (regarding firing pattern, weapons selection, and proportionality) and orientation (target location).

### 6.1.2 The Stimulus Domain: S

S consists of the domain of all perceivable stimuli. Each individual stimulus or percept s (where s ∈ S) is represented as a binary tuple (p, λ) having both a particular type or perceptual class p and a property of strength, λ, which can be reflective of its uncertainty. The complete set of all \( p \) over the domain \( S \) defines all the perceptual entities distinguishable to a robot, that is, those things that it was designed to perceive. This concept is loosely related to affordances [Gibson 79]. The stimulus strength \( \lambda \) can be defined in a variety of ways: discrete (e.g., binary: absent or present; categorical: absent, weak, medium, strong), or it can be real valued and continuous. \( \lambda \), in the context of lethality, can refer to the degree of discrimination of a candidate combatant target; in our case it may be represented as a real-valued percentage between -1 and 1, with -1 representing 100% certainty of a noncombatant, +1 representing 100% certainty of a combatant, and 0% unknown. Other representational choices may be developed in the future to enhance discrimination reasoning—for example, two separate independent values between [0,1], one each for combatant and noncombatant probability, which are maintained by independent ethical discrimination reasoners.

We define \( \tau \) as a threshold value for a given perceptual class \( p \), above which a behavioral response is generated. Often the strength of the input stimulus (\( \lambda \)) will determine whether or not to respond and the associated magnitude or type of the response, although other factors can influence this (e.g., habituation, inhibition, ethical constraints, etc.), possibly by altering the value of \( \tau \). In any case, if \( \lambda \) is positive, this denotes that the stimulus specified by \( p \) is present to some degree, whether or not a response is undertaken.

The primary \( p \) involved for this research in ethical autonomous systems involves the discrimination of an enemy combatant as a well-defined perceptual class. The threshold \( \tau \) in this case serves as a key factor in providing the necessary discrimination capabilities prior to the application of lethality in a battlefield autonomous system, and both the determination of \( \lambda \) for this particular \( p \) (enemy combatant) and the associated setting of \( \tau \) (threshold for engagement) provide some of the greatest challenges for the effective deployment of an ethical battlefield robot from a perceptual viewpoint.

It is important to recognize that certain stimuli may be of value to a behavior-based system in ways other than provoking a motor response. In particular they may have useful side effects upon the robot, such as inducing a change in a behavioral configuration even if they do not necessarily induce a motor response. Stimuli with this property will be referred to as perceptual triggers and are specified in the same manner as previously described (\( p, \lambda \)). Here, however, when \( p \) is sufficiently strong as evidenced by \( \lambda \), the desired behavioral side effect, a state change, is produced rather than direct motor action. This may involve the invocation of specific tactical behaviors if \(\lambda\) is sufficiently low (uncertain) such as reconnaissance in force*, reconnaissance by fire†, changing formation, or other aggressive maneuvers such as purposely brandishing or targeting a weapon system (without fire) or putting the robot itself at risk in the presence of the enemy (perhaps by closing the distance with the suspected enemy or by exposing it in the open leading to increased vulnerability and potential engagement by the suspected enemy). This is all in an effort to increase or decrease the certainty \(\lambda\) of the potential target p, as opposed to directly engaging a candidate target with unacceptably low discrimination. This should include new deliberate tactics that are unavailable to human soldiers, especially those regarding increased risk exposure to a potential, but yet uncertain, enemy.

### 6.1.3 The Behavioral Mapping: \(\beta\)

Finally, for each individual active behavior we can formally establish the mapping between the stimulus domain and response range that defines a behavioral function \(\beta\) where:

```
\(\beta(s) \rightarrow \mathbf{r}\)
```

\(\beta\) can be defined arbitrarily, but it must be defined over all relevant \(p\) in S. In the case where a specific stimulus threshold, \(\tau\), must be exceeded before a response is produced for a specific \(s = (p, \lambda)\), we have

```
\(\beta(p, \lambda) \rightarrow \text{[for all } \lambda < \tau \text{ then } \mathbf{r} = \varnothing \text{]} \quad * \text{ no response}^*\)
\(\text{else } \mathbf{r} = \text{arbitrary-function)} \quad * \text{ response}^*\)
```

where \(\varnothing\) indicates that no response is required given the current stimulus \(\mathbf{s}\). Associated with a particular behavior, \(\beta\), there may be a scalar gain value \(g\) (strength multiplier) further modifying the magnitude of the overall response \(\mathbf{r}\) for a given \(\mathbf{s}\).

```
\(\mathbf{r}' = g\mathbf{r}\)
```

These gain values are used to compose multiple behaviors by specifying their strengths relative one to another. In the extreme case, \(g\) can be used

* Used to probe an enemy's strength and disposition, with the option of a full engagement or falling back.

† A reconnaissance tactic, where a unit may fire on likely enemy positions to provoke a reaction. The issue of potential collateral casualties must be taken into account before this action is undertaken. Effective reconnaissance of an urban area is often difficult to achieve, thus necessitating reconnaissance by fire* [OPPR 98].
