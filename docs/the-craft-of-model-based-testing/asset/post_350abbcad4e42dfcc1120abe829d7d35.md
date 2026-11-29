
## Table 3.12 Mixed Entry Decision Table for the Railroad Crossing Gate Controller

| Rules | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| c1: Train count is... | 0 | 0 | 0 | 1 | 1 | 1 | 2 | 2 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| c2: Train arrives | T | T | F | F | T | T | F | F | T | T | F | F | T | T | F | F |
| c3: Train departs | T | F | T | F | T | F | T | F | T | F | T | F | T | F | T | F |
| a1: Lower gate | | x | | | | | | | | | | | | | | |
| a2: Raise gate | | | | | | | x | | | | | | | | | |
| a3: Do nothing | | | x | x | | | x | x | | | x | | | | x | |
| a4: Increment train count | | x | | | x | | | | x | | | | | | |
| a5: Decrement train count | | | | | | x | | | | x | | | | x | | |
| a6: Impossible | x | | x | | | | | | | | | | x | x | | |

“Impossible rules” are indicated by entries in action a6. Rules 1 and 3 are impossible because, if there are no trains in the intersection, how could one depart? Rules 13 and 14 are impossible because the three tracks are already occupied. The “Do nothing” actions when c2 and c3 are both true (rules 5 and 9) could be replaced by incrementing and decrement actions, but the Do nothing action shows how these would cancel each other out. (Also, decision tables do not represent time, so that is another reason for the Do nothing entries.)

## 3.4 Deriving Test Cases from Decision Tables

Deriving test cases from a decision table is possible, but the process can be awkward. The biggest problem is that decision tables are, or at least should be, declarative; thus order cannot be relied on. This is exacerbated if a decision table is optimized, because the optimization process may permute all or any of the conditions, actions and rules. The sequential nature of a test case is therefore easily lost. This is often compounded by the fact that simplification may obscure interesting test cases.

On the plus side, we can have a deserved sense of completeness if a decision table is developed correctly. Also, as we can recognize redundancy and nondeterminism, the corresponding test cases can avoid these problems. Completeness is limited, however—we can never automatically detect a missing condition, or a missing action. This is where domain experience comes in, and why deriving test cases from a decision table is best done manually. Decision tables can be appropriate for computational applications; less so for event-driven applications. Further, if events and data contexts are carefully separated in the condition stub, it will be easier to identify context-sensitive input events. Rules are good sources for test cases in computational, decision-intensive applications. In event-driven applications, a test case will probably correspond to a sequence of rules.

### 3.4.1 The Insurance Premium Problem Decision Table

The definition of the Insurance Premium Problem (Chapter 1) supports nearly direct development of a Mixed Entry Decision Table. The age and “at fault claims” variables have defined ranges that lead directly to the extended entry conditions c1 and c2 in Table 3.13. The premium reductions are both boolean, so conditions c3 and c4 are limited entry conditions. For space reasons, Table 3.13 is split into four parts. There are no impossible rules, nor are there any Do Nothing actions. The conditions where insurance is denied are in Table 3.13, Part 4.

As would be true for any application, the possibility of developing a complete decision table is a major benefit—we know that nothing is missing. The declarative property of decision tables is potentially problematic here. The age-based multiplier should be applied before adding the penalties due to “at fault” claims; otherwise the claims penalty could be unduly increased. There is nothing to prevent this if the absolute declarative nature of decision tables is used to generate test cases—this is where domain experience is needed.

There are 39 distinct rules in the MEDT for the Insurance Premium Problem. Each rule defines an abstract test case, and they correspond to the paths in the Insurance Premium Flowchart in Chapter 2. Reducing these to concrete test cases cannot be derived from the decision table. These 39 test cases align closely with those derived from the flowchart in Chapter 2, except for the compound condition age < 16 or age > 90. Table 3.14 can be derived from Table 3.13 (Part 1). Table 3.15 cannot be derived from Table 3.13, but it is easily developed (manually) from the rules in Table 3.13.

### Table 3.13 Insurance Premium Problem Decision Table (Part 1)

| c1. Age | 16 <= age < 25 | | | | | | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| c2. At fault claims | 0 | 0 | 0 | 0 | 1 to 3 | 1 to 3 | 1 to 3 | 1 to 3 | 4 to 10 | 4 to 10 | 4 to 10 | 4 to 10 |
| c3. goodStudent? | T | T | F | F | T | T | F | F | T | T | F | F |
| c4. nonDrinker? | T | F | T | F | T | F | T | F | T | F | T | F |
| a1. Base times 1.5 | x | x | x | x | x | x | x | x | x | x | x | x |
| a2. Base times 1 | | | | | | | | | | | | |
| a3. Base times 1.2 | | | | | | | | | | | | |
| a4. add $0 to Base | x | x | x | x | | | | | | | | |
| a5. add $100 to Base | | | | | x | x | x | x | | | | |
| a6. add $300 to Base | | | | | | | | | x | x | x | x |
| a7. subtract $50 from Base | x | x | | | x | x | | | x | x | | |
| a8. subtract $75 from Base | x | | x | | x | | x | | x | | x | |
| Rule | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |

### Table 3.13 Insurance Premium Problem Decision Table (Part 2)

| c1. Age | 25 <= age < 65 | | | | | | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| c2. At fault claims | 0 | 0 | 0 | 0 | 1 to 3 | 1 to 3 | 1 to 3 | 1 to 3 | 4 to 10 | 4 to 10 | 4 to 10 | 4 to 10 |
| c3. goodStudent? | T | T | F | F | T | T | F | F | T | T | F | F |
| c4. nonDrinker? | T | F | T | F | T | F | T | F | T | F | T | F |
| a1. Base times 1.5 | | | | | | | | | | | | |
| a2. Base times 1 | x | x | x | x | x | x | x | x | x | x | x | x |
| a3. Base times 1.2 | | | | | | | | | | | | |
| a4. add $0 to Base | x | x | x | x | | | | | | | | |
| a5. add $100 to Base | | | | | x | x | x | x | | | | |
| a6. add $300 to Base | | | | | | | | | x | x | x | x |
| a7. subtract $50 from Base | x | x | | | x | x | | | x | x | | |
| a8. subtract $75 from Base | x | | x | | x | | x | | x | | x | |
| Rule | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 |

### Table 3.13 Insurance Premium Problem Decision Table (Part 3)

| c1. Age | 65 <= age <= 90 | | | | | | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| c2. At fault claims | 0 | 0 | 0 | 0 | 1 to 3 | 1 to 3 | 1 to 3 | 1 to 3 | 4 to 10 | 4 to 10 | 4 to 10 | 4 to 10 |
| c3. goodStudent? | T | T | F | F | T | T | F | F | T | T | F | F |
| c4. nonDrinker? | T | F | T | F | T | F | T | F | T | F | T | F |
| a1. Base times 1.5 | | | | | | | | | | | | |
| a2. Base times 1 | | | | | | | | | | | | |
| a3. Base times 1.2 | x | x | x | x | x | x | x | x | x | x | x | x |
| a4. add $0 to Base | x | x | x | x | | | | | | | | |
| a5. add $100 to Base | | | | | x | x | x | x | | | | |
| a6. add $300 to Base | | | | | | | | | x | x | x | x |
| a7. subtract $50 from Base | x | x | | | x | x | | | x | x | | |
| a8. subtract $75 from Base | x | | x | | x | | x | | x | | x | |
| Rule | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 35 | 36 |

### Table 3.13 Insurance Premium Problem Decision Table (Part 4)

| c1. Age | <16 | >90 | - |
| :--- | :--- | :--- | :--- |
| c2. At fault claims | - | - | >10 |
| c3. goodStudent? | - | - | - |
| c4. nonDrinker? | - | - | - |
| a9. cannot be insured | x | x | x |
| Rule | 37 | 38 | 39 |

### 3.4.2 The Garage Door Controller Decision Table

Table 3.16 is the decision table model for the Garage Door Controller. It shows exactly which events occur in the possible given conditions of the garage door (entries to condition c1). It is split into two parts for space reasons: Part 1 deals with closing the garage door; part 2 deals with opening the door. We can also see the presence of context-dependent input events—for example, in rule 1, the response to a control signal is to start the drive motor in the down direction, and in rule 5, the motor is stopped for the same input event. Table 3.16 uses the "FI" (must be false) notation to show the proscribed events in each context (some of which are indicated by the impossible rules). This also follows a common modeling convention that prohibits simultaneous events. As this table always allows every event in each context, we have several impossible rules.

The easy answer for deriving test cases is that a rule is/should be a test case. The problem is, the rules are very short, only involving one input event. As such, they are better understood as stimulus/response pairs. In Chapter 4, we shall see that these

| Preconditions | Base, Age, Claims, goodStudent, and nonDrinker are known |
| :--- | :--- |
| Inputs | Actions |
| 1. Age in 16 <= age < 25 | 2. Multiply Base by 1.5 |
| 3. Claims = 0 | 4. Multiply Base by 1.0 |
| 5. goodStudent is True | 6. Subtract $50 from Base |
| 7. nonDrinker is True | 8. Subtract $75 from Base |
| Postconditions | Base contains the premium value |

| Preconditions | Base = $600 |
| :--- | :--- |
| Inputs | Actions |
| 1. age = 20 | 2. $900 = $600 * 1.5 |
| 3. claims = 0 | 4. $900 = $900 - $0 |
| 5. goodStudent is True | 6. $850 = $900 - $50 |
| 7. nonDrinker is True | 8. $775 = $850 - $75 |
| Postconditions | Premium = $775 |
