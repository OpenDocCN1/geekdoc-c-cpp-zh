
occurrence of actions is reserved for the description of communication. In a discrete-time theory, action execution within a certain time slice can be dealt with as in untimed process algebra, but in a dense-time theory, a closer look has to be given to simultaneous execution of actions, as actions in unrelated parts of a system might occur at the same moment of time. Then, the usual choice in process algebra is to allow actions to execute consecutively at the same moment of time, rather than the alternative of using so-called multi-actions for such an occurrence.

## Time-stamped versus two-phase description

Capturing the timing aspects of a process can essentially be done in two ways. One way is to attach to each action a moment in time, or a time slice. This way of describing time is called time-stamping. The other way is to denote the passage of time itself in between actions explicitly. This way of describing time is paraphrased as the two-phase description of time. To stay as close as possible to the untimed transition systems and the syntax of the process theories in the previous chapters, in this chapter, a two-phase approach is used at the syntactical level of description. On the other hand, semantically, a time-stamped treatment is followed. The latter allows a better treatment of time determinism (to be treated next), and allows easier extensions.

## Time determinism versus time non-determinism

In the previous chapters, the execution of an action resulted in resolving a possible choice between alternatives. Thus, in a term a + b + 1, it is possible to execute a and thereby not do b, or to execute b and thereby not do a. As long as neither action has occurred, the choice is not determined. Now it can be the case that a and b are constrained in time; for example, it might happen that a can only occur in the following time slice (after one 'tick' event has occurred), and that b can only occur in the time slice thereafter (after two ticks). Then, when the first tick occurs, no choice is made, as both actions are still possible. This is called time determinism: it is not possible that time evolves in different ways. Thus, the tick event is different from an action in this respect. Most timed process algebras adopt the principle of time determinism, but there are exceptions.

Continuing the example, after the first tick, the action a can be executed, thereby disabling b. In this book, it is also allowed that a second tick event occurs, thereby moving to the following time slice, in which the choice for b can be effectuated. The occurrence of the second tick disables the occurrence of a, as the time slice in which it should occur has passed. Thus, the passage of time can disable a choice. This is called weak time determinism. When the principle of strong time determinism is adopted, on the other hand, then the second tick cannot be executed, and in this example, necessarily $a$ must occur, and action execution has priority over passage of time. Adopting weak time determinism as is done here adheres to the intuition of alternative composition. Moreover, it makes it easy to describe timeouts.

## Interpretation of untimed processes

A crucial point in the development of the timed process theory in this chapter is the relation between the untimed process theories of the previous chapters and the timed process theory of this chapter. The view adopted in this book is that the timed process theory should be an equationally conservative ground-extension of the untimed interpreted process theory. As a consequence, every untimed process term should be interpreted in the timed setting in a consistent and meaningful way, especially, taking care to respect the identities between untimed processes. Basically, there are two ways of interpreting an untimed process. The first one is to assume all action execution to take place in one and the same time slice. The second one is to assume all action execution to take place arbitrarily dispersed over time though still respecting the ordering of actions as described in the untimed process term. This last interpretation fits better with an engineering discipline where first an untimed model is given, and after verification of the functional behavior, timing information is added to perform some timeliness verification. Hence, in this chapter, a timed process theory is developed that is a conservative ground-extension of the untimed theory under the interpretation that untimed actions can take place at an arbitrary moment in time.

## 9.2 Timed transition systems

### Definition 9.2.1 (Timed transition-system space)

In order to extend a transition-system space to take timing into account, both action execution and termination are extended with an extra parameter, a natural number that indicates after how many ticks the action or termination takes place. Moreover, there is an extra predicate $\rightsquigarrow$ that indicates how many ticks are possible from a given state.

A timed transition-system space over a set of labels $L$ is a set $S$ of states, equipped with one quaternary relation $\rightarrow$ and two binary relations $\downarrow$ and $\rightsquigarrow$:

- (i) $\rightarrow \subseteq S \times \mathbf{N} \times L \times S$ is the set of transitions;
- (ii) $\downarrow \subseteq S \times \mathbf{N}$ is the set of terminating states;
- (iii) $\rightsquigarrow \subseteq S \times \mathbf{N}$ is the set of possible delays.

The notation $s \xrightarrow{a}{n} t$ is used for $(s, n, a, t) \in \rightarrow$, and means intuitively that from state $s$, after $n$ ticks, action $a$ can be executed resulting in state $t$; next, \( s \downarrow_n \) is used for \( (s, n) \in \downarrow \), and means that from state \( s \), after \( n \) ticks, termination is possible; finally, \( s \rightsquigarrow_n \), notation for \( (s, n) \in \rightsquigarrow \), means that \( n \) ticks are possible from state \( s \). The following implication is assumed to hold: whenever \( s \rightarrow^a t \) or \( s \downarrow_n \), then \( s \rightsquigarrow_n \). Note that a state may satisfy other \( \rightsquigarrow_n \) predicates in addition to those that are implied by the transitions and termination options. These can be used to specify timing behavior independent of actions or termination.

In the rest of this chapter, assume that \( (S, L, \rightarrow, \downarrow, \rightsquigarrow) \) is a timed transition-system space. Each state \( s \in S \) can be identified with a timed transition system that consists of all states and transitions reachable from \( s \). The notion of reachability is defined by generalizing the transition relations.

### Definition 9.2.2 (Reachability)

The reachability relation \( \rightarrow^* \subseteq S \times S \) is defined inductively as follows:
- (i) \( s \rightarrow^* s \) for each \( s \in S \);
- (ii) for all \( s, t, u \in S, n \in \mathbf{N} \), and \( a \in L \), if \( s \rightarrow^* t \) and \( t \xrightarrow{a} u \), then \( s \rightarrow^* u \).

A state \( t \in S \) is said to be reachable from state \( s \in S \) if and only if \( s \rightarrow^* t \).

### Definition 9.2.3 (Timed transition system)

For each state \( s \in S \), the *timed transition system* associated with \( s \) consists of all states reachable from \( s \), and has the transitions and terminating states induced by the timed transition-system space. State \( s \) is called the *initial state* or *root* of the timed transition-system associated with \( s \). Usually, ‘timed transition system \( s \)’ is used to refer to the timed transition system associated with \( s \).

The graphical representation of timed transition systems is similar to the graphical representation of transition systems in the previous chapters. The arrows and terminations have a natural number as an additional label. The \( \rightsquigarrow \) predicates are omitted if these are implied by other arrows or terminations, and are denoted with dotted arrows annotated with natural numbers otherwise.

### Example 9.2.4 (Timed transition system of the caller process)

The timed transition system in Figure 9.1 represents the caller process described in the introduction to this chapter. From state 0, there is a transition for every \( n \in \mathbf{N} \); state 4 has a transition for every \( m \in \mathbf{N} \).

### Example 9.2.5 (Timed transition system)

Figure 9.2 shows another example of a timed transition system. In the initial state, it has among others an
