![](bbox=[0.126, 0.102, 0.453, 0.303])

Fig. 1: Overall JCircus Validation Strategy

elements of a set of Circus specifications, ensuring maximum Decision-Coverage of the JCircus source code.

This paper is organised as follows. In Section 2, we introduce the relevant preliminary material. Section 3 details our strategy for validating JCircus, briefly explaining the Circus operational semantics and how it is used to generate the JPF model used to model check the generated Java code. Finally, Section 4 describes related work and Section 5 summarises our results and future directions of our work.

# 2. Preliminaries

# 2.1 Circus

Circus [1] is a formal specification language that combines Z [2], CSP [3] and Dijktra's language of guarded commands [10]. This combination makes Circus suitable to represent concurrent systems with complex data structures. Circus has an associated refinement calculus [4] with rules that allow transformations from a centralised abstract specification to a concrete distributed implementation.

A Circus specification is defined in terms of paragraphs. Each of these paragraphs can either be a Z paragraph, a channel definition, a channel set definition, or a process declaration. The declaration of a process is composed of its name (possibly followed by parameters) and its definition. A process may be explicitly defined, or it may be defined in terms of other processes (compound processes). When a process is explicitly defined, besides the definitions of the state (using Z) and the main action, we have in its body Z operations on the state and definitions of (possibly parametrised) actions; they are used to specify the main action of the process.

An action can be a schema expression, a guarded command, an invocation to a previous defined action, or a combination of these constructs using CSP operators. Furthermore, state components and local variables may be renamed; however, no channel name can be changed.

```
process CONTROLLER ≜ begin
state ACSTT == preferred : N
INIT ≜ preferred := 25
CTR ≜
μ X • switchoff → Skip
□ preferred ≠ np → preferred := np; X
□ staticycle → getplug?p → getturn?t →
gettemp?p →
(p = IN = t = ON ∧ tp ≤ preferred) &
cooldown?preferred → endcycle → X
□ (p = IN ∧ t = ON ∧ tp ≤ preferred) &
cooldown?tp → endcycle → X
□ p = OUT ∨ t = OFF) &
endcycle → X
endcycle → X
• INIT; CTR
end
process SENSOR ≜ begin
state SensorSt == memory : N]
INIT ≜ memory := 0
SNSR ≜ μ X • readtemp?nt → memory := nt; X
gettemp!memory → X
□ switchoff → Skip
• INIT; SNSR
end
process AIRCONTROLLER ≜
(CONTROLLER [| {| gettemp, switchoff |} |] SENSOR)
\{| gettemp |}
```

Fig. 2: The specification of the CONTROLLER

Circus has three primitive actions: Skip, Stop and Chaos. The action Skip terminates successfully and does not change the state. The second action deadlocks and Chaos diverges. The prefixing operator is standard, but a guard construction may be associated with it. For instance, if a given Z predicate p is true, the action p&c!x → A inputs a value through channel c and assigns it to the locally defined variable x, and then behaves like A, which has x in scope. If, however, the condition p is false, the same action deadlocks. Such enabling conditions like p may be associated with any action.

In order to illustrate Circus, we present the specification of a room controller that regulates its temperature according to the preference of the user. The room has a controller that receives the preferred temperature of the user and outputs an air with a temperature that cools down the room accordingly. There is a sensor that captures the environment temperature and communicates it to the controller. In order to work, the air controller needs to be plugged in and turned on. We present the specification of the controller in Figure 2.

The process CONTROLLER has a single state component, preferred, that stores the current preferred temperature. Furthermore, this process has two actions, INIT and CTR. The