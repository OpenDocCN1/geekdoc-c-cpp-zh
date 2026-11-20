# Rules for Forming Structured Programs

Figure 5.22 shows the rules for forming structured programs. The rules assume that action states may be used to indicate any action. The rules also assume that we begin with the simplest activity diagram (Fig. 5.23) consisting of only an initial state, an action state, a final state and transition arrows.

| Rules for forming structured programs |
| :--- |
| 1. Begin with the simplest activity diagram (Fig. 5.23). |
| 2. Any action state can be replaced by two action states in sequence. |
| 3. Any action state can be replaced by any control statement (if, if...else, switch, while, do...while or for). |
| 4. Rules 2 and 3 can be applied as often as you like and in any order. |

Fig. 5.22 | Rules for forming structured programs.

![](bbox=[0.45, 0.405, 0.55, 0.535])

Fig. 5.23 | Simplest activity diagram.

Applying the rules in Fig. 5.22 always results in a properly structured activity diagram with a neat, building-block appearance. For example, repeatedly applying rule 2 to the simplest activity diagram results in an activity diagram containing many action states in sequence (Fig. 5.24). Rule 2 generates a stack of control statements, so let's call rule 2 the stacking rule. The vertical dashed lines in Fig. 5.24 are not part of the UML—we use them to separate the four activity diagrams that demonstrate rule 2 of Fig. 5.22 being applied.

Rule 3 is called the nesting rule. Repeatedly applying rule 3 to the simplest activity diagram results in one with nearly nested control statements. For example, in Fig. 5.25, the action state in the simplest activity diagram is replaced with a double-selection (if...else) statement. Then rule 3 is applied again to the action states in the double-selection statement, replacing each with a double-selection statement. The dashed action-state symbol around each double-selection statement represents the action state that was replaced. [Note: The dashed arrows and dashed action-state symbols shown in Fig. 5.25 are not part of the UML. They're used here to illustrate that any action state can be replaced with a control statement.]

Rule 4 generates larger, more involved and more deeply nested statements. The diagrams that emerge from applying the rules in Fig. 5.22 constitute the set of all possible structured activity diagrams and hence the set of all possible structured programs. The