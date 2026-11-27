
# Table 14.11 Threads for Context-Sensitive Input Events

| Thread | Keystroke | Screen | Logical Meaning |
|---|---|---|---|
| 6 | Cancel | 2 | PIN Entry error |
| 14 | Cancel | 5 | Transaction selection error |
| 15 | Cancel | 6 | Account selection error |
| 16 | Cancel | 7 | Amount selection error |
| 17 | Cancel | 8 | Amount selection error |
| 18 | Cancel | 13 | Deposit envelope not ready |
| 1 | B1 | 5 | Balance |
| 1 | B1 | 6 | Checking |
| 19 | B1 | 10 | Yes (a nonwithdrawal transaction) |
| 20 | B1 | 12 | Yes (a nondeposit transaction) |
| 12 | B1 | 14 | Yes (another transaction) |
| 2 | B2 | 5 | Deposit |
| 3 | B2 | 6 | Savings |
| 21 | B2 | 10 | No (no additional transaction) |
| 22 | B2 | 12 | No (no additional transaction) |
| 1 | B2 | 14 | No (no additional transaction) |

involves the balance of an account. Consider two threads — one that deposits $40 to an account, and a second that withdraws $80 — and suppose that the balance obtained from the central bank at the Card Entry stage is $50. Two possibilities exist: one is to use the central bank balance, record all transactions, and then resolve these when the daily posting occurs. The other is to maintain a running local balance, which is what would be shown on a balance inquiry transaction. If the central bank balance is used, the withdrawal transaction is rejected; but if the local balance is used, it is processed. This detail was not addressed in our specification; we will revisit this when we discuss thread interaction in Chapter 15.

Another prominent untested portion of the SATM system is the Amount Entry process that occurs in screens 7 and 8. The possibility of a cancel keystroke at any point during amount entry produces a multiplicity greater than that of PIN Entry. A more subtle (and therefore more interesting) test for Amount Entry can be used. What actually happens when we enter an amount? To be specific, suppose we wish to enter $40.00. We expect an echo after each digit keystroke, but in which position does the echo occur? Two obvious solutions are available: always require six digits to be entered (so we would enter ‘004000’) or use the high-order digits first and shift left as successive digits are entered, as shown in Figure 14.9. Most ATM systems use the shift approach, and this raises the subtle point: How does the ATM system know when all amount digits have been entered? The ATM system clearly cannot predict that the deposit amount is $40.00 instead of $400.00 or $4000.00 because no “enter” key is used to signify when the last digit has been entered. The reason for this digression is that this is a good example of the kind of detail discovered by testers that is often missing from a requirements specification. (Such details would likely be found with either Rapid Prototyping or using an executable specification.)

![](img/7c7320dd48da670d4f4cad64e5051f36_278_0.png)

Figure 14.9 Digit echoes with left shifts.

## 14.7 System Testing Guidelines

If we disallow compound sessions (more than one transaction) and if we disregard the multiplicity due to Amount Entry possibilities, there are 435 distinct threads per valid account in the SATM system. Factor in the effects of compound sessions and the Amount Entry possibilities, and tens of thousands of threads are possible for the SATM system. We end this chapter with three strategies to deal with the thread explosion problem.

### 14.7.1 Pseudostructural System Testing

When we studied unit testing, we saw that the combination of functional and structural testing yields a desirable cross-check. We have something similar with system-level threads: we defined ten system-level, functional coverage metrics in Section 14.5, and two graph-based metrics (node and edge coverage) in Section 14.4. We can use the graph-based metrics as a cross-check on the functional threads in much the same way that we used DD-Paths at the unit level to identify gaps and redundancies in functional test cases. We can only claim pseudostructural testing (Jorgensen, 1994) because the node and edge coverage metrics are defined in terms of a control model of a system and are not derived directly from the system implementation. (Recall that we started out with a concern over the distinction between reality and models of reality.) In general, behavioral models are only approximations of a system's reality, which is why we could decompose our models down to several levels of detail. If we made a true structural model,

its size and complexity would make it too cumbersome to use. The big weakness of pseudostructural metrics is that the underlying model may be a poor choice. The three most common behavioral models (decision tables, finite state machines, and Petri nets) are appropriate, respectively, to transformational, interactive, and concurrent systems.

Decision tables and finite state machines are good choices for ASF testing. If an ASF is described using a decision table, conditions typically include port input events, and actions are port output events. We can then devise test cases that cover every condition, every action, or, most completely, every rule. As we saw for finite state machine models, test cases can cover every state, every transition, or every path.

Thread testing based on decision tables is cumbersome. We might describe threads as sequences of rules from different decision tables, but this becomes very messy to track in terms of coverage. We need finite state machines as a minimum, and if any form of interaction occurs, Petri nets are a better choice. There, we can devise thread tests that cover every place, every transition, and every sequence of transitions.

### 14.7.2 Operational Profiles

In its most general form, Zipf's Law holds that 80% of the activities occur in 20% of the space. Activities and space can be interpreted in numerous ways: people with messy desks hardly ever use most of their desktop clutter; programmers seldom use more than 20% of the features of their favorite programming language; and Shakespeare (whose writings contain an enormous vocabulary) uses a small fraction of his vocabulary most of the time. Zipf's Law applies to software (and testing) in several ways. The most useful interpretation for testers is that the space consists of all possible threads, and activities are thread executions (or traversals). Thus, for a system with many threads, 80% of the execution traverses only 20% of the threads.

Recall that a failure occurs when a fault is executed. The whole idea of testing is to execute test cases such that, when a failure occurs, the presence of a fault is revealed. We can make an important distinction: the distribution of faults in a system is only indirectly related to the reliability of the system. The simplest view of system reliability is the probability that no failure occurs during a specific time interval. (Notice that no mention is even made of faults, the number of faults, or fault density.) If the only faults are “in the corners” on threads that are seldom traversed, the overall reliability is higher than if the same number of faults were on “high-traffic” threads. The idea of operational profiles is to determine the execution frequencies of various threads and to use this information to select threads for system testing. Particularly when test time is limited (usually), operational profiles maximize the probability of finding faults by inducing failures in the most frequently traversed threads.

One way to determine the operational profile of a system is to use a decision tree. This works particularly well when system behavior is modeled in hierarchic state machines, as we did with the SATM system. For any state, we find (or estimate) the probability of each outgoing transition (the sum of these must be 1). When a state is decomposed into a lower level, the probabilities at the lower

![](img/7c7320dd48da670d4f4cad64e5051f36_280_0.png)

Figure 14.10 Transition probabilities for the SATM system.

level become “split edges” at the upper level. Figure 14.10 shows the result of this with hypothetical transition probabilities. Given the transition probabilities, the overall probability of a thread is simply the product of the transition probabilities along the thread. Table 14.12 shows this calculation for the most and least frequent threads.

Operational profiles provide a feeling for the traffic mix of a delivered system. This is helpful for reasons other than only optimizing system testing. These profiles can also be used in conjunction with simulators to get an early indication of execution time performance and system transaction capacity. Many times, customers are a good source of traffic mix information, so this approach to system testing is often well received simply because it makes an attempt to replicate the reality of a delivered system.

# Table 14.12 Thread Probabilities

| Common Thread | Probabilities | Rare Thread | Probabilities |
|---|---|---|---|
| Legitimate Card | 0.95 | Legitimate Card | 0.95 |
| PIN OK 1st try | 0.90 | Bad PIN 1st try | 0.10 |
| Withdraw | 0.85 | Bad PIN 2nd try | 0.10 |
| Normal | 0.85 | PIN OK 3rd try | 0.90 |
| | | Withdraw | 0.85 |
| | | Low Cash | 0.01 |
| | 0.6177375 | | 0.00072675 |
