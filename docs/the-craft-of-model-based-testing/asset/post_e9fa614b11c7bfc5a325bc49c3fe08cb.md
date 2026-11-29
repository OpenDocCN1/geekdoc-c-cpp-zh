
## Table 3.16 Garage Door Controller Decision Table (Part 1)

| Rule | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| c1. Door is | Up | Up | Up | Up | Up | Closing | Closing | Closing | Closing | Stopped Going Down | Stopped Going Down | Stopped Going Down |
| c2. control device signal | T | F | F | F | T | F | F | F | T | F | F | F |
| c3. end of down track reached | F | T | F | F | F | T | F | F | F | T | F | F |
| c4. end of up track reached | F | F | T | T | F | F | T | T | F | F | T | F |
| c5. light beam interruption | F | F | F | T | F | F | F | T | F | F | F | T |
| a1. start drive motor down | x | | | | | | | | | x | | |
| a2. start drive motor up | | | | | | | | | | | | |
| a3. stop drive motor | | | | | | x | x | | | | | |
| a4. reverse motor down to up | | | | | | | | | x | | | |
| a5. do nothing | | | | | x | | | | | | | x |
| a6. impossible | | x | x | | | | x | | | x | x | |
| a7. repeat table | x | | | | x | x | x | | x | x | | x |

## Table 3.16 Garage Door Controller Decision Table (Part 2)

| Rule | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| c1. Door is | Down | Down | Down | Down | Opening | Opening | Opening | Opening | Stopped Going Up | Stopped Going Up | Stopped Going Up | Stopped Going Up |
| c2. control device signal | T | F | F | F | T | F | F | F | T | F | F | F |
| c3. end of down track reached | F | T | F | F | F | T | F | F | F | T | F | F |
| c4. end of up track reached | F | F | T | T | F | F | T | T | F | F | T | F |
| c5. light beam interruption | F | F | F | T | F | F | F | T | F | F | F | T |
| a1. start drive motor down | | | | | | | | | | | | |
| a2. start drive motor up | x | | | | | | | | x | | | |
| a3. stop drive motor | | | | | x | | x | | | | | |
| a4. reverse motor down to up | | | | | | | | | | | | |
| a5. do nothing | | | | x | | | | x | | | | x |
| a6. impossible | | x | x | | | x | | | | x | x | |
| a7. repeat table | x | | | x | x | | x | x | x | | | x |

rule-based stimulus/response pairs align nicely with transitions in the finite state machine (FSM) description of the Garage Door Controller. Driving “full” test cases from Table 3.16 is possible, but only manually. Domain experience is required to deduce sensible sequences of rules that are only hinted at by action a7. The Repeat Table action. The declarative property is another complicating factor—there are some “natural” orders of rule selection and execution, but these are not expressed. Another problem is that the decision table is a “one time” description. There is no way to show the possible cycles of stopping and restarting a door in motion unless the repeat table action is selected.

### 3.4.3 Test Cases for the Garage Door Controller

On the surface, the 24 rules in the Garage Door Controller, MEDT would suggest 24 test cases. The five “do nothing” actions (Rules 4, 12, 16, 20, and 24) are curious—how do you test for nothing happening? Each of these rules involves the light beam interruption event, but that event is only active when the door is closing (rule 8). These five “do nothing” rules are examples of a physically possible event that is ignored. (Later, in Chapter 8, we will be able to take a much closer look at how the light beam sensor is enabled and disabled.) The ten impossible cases (Rules 2, 3, 7, 10, 11, 14, 15, 18, 22, and 23) are physically impossible; they refer to the end-of-track events when they cannot possibly occur. We are left with nine “actual” test cases (Rules 1, 5, 6, 8, 9, 13, 17, 19, and 21). As the actions are all legitimate port output events, these nine are concrete test cases. As previously noted, they are short stimulus/response pairs. We can connect these rule-based, short test cases into rule sequences that are more similar to end-to-end test cases. The five test cases from Chapter 2 (Table 2.3) are shown in Table 3.17 as sequences of rules.

## Table 3.17 Rule Sequences for Garage Door Test Cases

| Sample Garage Door Decision Table Rule Sequences | | |
|---|---|---|
| Path | Description | Rule Sequence |
| 1 | Normal door close | 1, 6 |
| 2 | Normal door close with one intermediate stop | 1, 5, 9, 6 |
| 3 | Normal door open | 13, 17 |
| 4 | Normal door open with one intermediate stop | 13, 17, 21, 19 |
| 5 | Closing door with light beam interruption | 1, 8, 19 |

### 3.5 Advantages and Limitations

Decision tables are clearly the model of choice for logic-intensive applications. This is particularly true when conditions refer to equivalence classes that have dependencies, as in NextDate. Also, the ability to algebraically simplify decision tables results in an elegant approach to minimization. Calculations can only be expressed as actions, but the absence of order is problematic. Finally, input events must be represented as conditions, and output events as actions, but again, the lack of order makes this approach inadequate for event-driven applications. Table 3.18 summarizes the behavioral issue representation of decision tables.

### 3.6 Lessons Learned from Experience

I was a member of the CODASYL Decision Table Task Group during the 1970s. We were tasked with creating a “definitive” description of decision tables, including recommended best practices. The final product was published by the Association for Computing Machinery (ACM) in an enlarged, paperback edition. Along the way, we had several interesting episodes. One was when the task group member from Belgium, Maurice Verhelst, proposed that we make a decision table for recently enacted rent control laws that were very confusing. At the following quarterly meeting, we merged individual submissions into a solid decision table that clarified many of the issues, including a couple of inconsistencies.

Another task group member, Lewis Reinwald, had a decision table-based program to clean up FORTRAN programs that had been heavily modified, usually by a variety of developers who either did not understand the original program or the many previous changes to it. In a test case, Mr. Reinwald took a large, heavily maintained, (nightmare) FORTRAN program of more than 2000 source statements, simplified the decision table derived from the source code, “cleaned up” the decision table manually, and then generated an improved version of the original program. The improved version was on the order of 800 statements.

From 1978 to 1981, I worked for the Italian subsidiary of my employer. As part of the requirement specification process, we used a combination of finite state machines that were further detailed by decision tables. We repeatedly found that the structure of the decision tables forced consideration of situations that otherwise would not have been recognized until very late in the development.

In my university classes, I used an example of teacher retirement incentives that was passed by the state legislature. It contains a pair of dependent conditions and results in an ambiguous definition of retirement benefit computation. The common thread among these three vignettes is that decision tables can be very effective at clarifying confusing business rules.

## Table 3.18 Representation of Behavioral Issues with Decision Tables

| Issue | Represented? | Example |
| --- | --- | --- |
| Sequence | No | Decision tables are/should be declarative |
| Selection | Yes | The whole point of decision tables! |
| Repetition | Yes | Must use a repeat table action |
| Enable | Indirectly | An enabling condition in conjunction with remaining enabled conditions |
| Disable | Indirectly | A disabling condition in conjunction with remaining enabled conditions |
| Trigger | No | |
| Activate | Indirectly | Only in the sense of successive enabling and disabling rules, BUT there is no sense of order, so this is VERY tenuous |
| Suspend | Indirectly | A true suspending condition in combination with the remaining condition entries either don't care or F |
| Resume | No | |
| Pause | No | |
| Conflict | No | |
| Priority | No | |
| Mutual exclusion | Yes | Rules are mutually exclusive |
| Concurrent execution | No | |
| Deadlock | No | |
| Context-sensitive input events | Yes | Event is one condition, contexts are separate conditions |
| Multiple-context output events | Yes | Same action(s) in different rules |
| Asynchronous events | No | |
| Event quiescence | No | |
