
We return to the address list task (Figure 1) that was discussed in Section 2. Figure 4 shows a sequence of actions and attributes that constitute an editing trace for the first block of this task, one line per action. The actions involved are typing a string of characters, clicking to reposition the cursor, and selecting a stretch of text. The first line of the figure represents the initial placement of the cursor after “Bix, u.” This is a *locale* action, and its attributes are recorded: local context (between “Bix, u” and “2416”); distance from the previous location—in this case, the beginning of the example—in characters (10), words (2) and lines (0); and lexical attributes (beginning of word; middle of line; paragraph and file). The second line represents the RETURN typed at that point; and so on. The sequence of ovals down the left-hand side represents the initial “program” that is created from the example, in state-transition form. Note that the system ignores extraneous actions such as consecutive mouse-clicks when recording a trace.

The program-creation mechanism generalizes the trace of Figure 4 into the procedure of Figure 5. The user is not involved in this generalization process: it takes place entirely behind the scenes. Nodes are considered to be mergeable whenever their actions (and parameters, where appropriate) are identical. For example, T1, T3, and T5 are mergeable, as are T2, T4 and T6. Whenever nodes are merged, loops are formed. However, mergeable nodes are only actually merged providing this does not create a branch into the body of an already-formed loop. For example, step T8 of the trace in Figure 4 is not merged with state S2 of Figure 5 even though they have the same action, since that would involve branching into a loop.

For *locale* actions, the attributes need to be generalized. An example of generalization is shown in Figure 6. The sequence generalizer determines that trace elements T1, T3, and T5 should be merged, and combines their attributes into those for state S1 of the program in Figure 5. This specifies that a “click” action occurs between “[character] *,” and “[alphabetic] **,” on the same line as the current position (because “distance” in “lines” is 0), and at the beginning of a word. (“[character] **” and “[alphabetic] **” are abbreviated “(c)” and “(a)” ** in the figures.)

### Figure 4. Trace for first block of address list task

| Action | Attributes |
| :--- | :--- |
| | ...... context ...... ...... distance ...... ...... position ...... |
| | before after chars words lines word line para file |
| 11 click | Bix, # 2416 +10 +2 0 beg mid mid mid |
| 12 type RETURN | |
| 13 click | N.W., # Calgary +19 +4 0 beg mid mid mid |
| 14 type RETURN | |
| 15 click | Calgary, # T2M +9 +1 0 beg mid mid mid |
| 16 type RETURN | |
| 17 select '284-4983' | |
| 18 type RETURN | |

Once a program has been created from the trace of actions on the first block of text, it is executed on subsequent blocks, with the assistance of the user where necessary. (In fact, it might have been better to undo the modifications and re-execute the procedure on the first block of text as well, both to provide an initial round of debugging and to show the user what has—and what has not—been learned. In the present example the procedure would fail on the first block in exactly the same way as it does on the second.)

Consider applying the program of Figure 5 to the second block (in this case, line) of Figure 1. State S1 finds the first comma (after the name) and S2 suggests a RETURN character, which is accepted by the user. A position satisfying S1 (after “Suite#1, #”) is found before one satisfying S3, and so S2 suggests another RETURN, also accepted. Now S1 finds the comma after “Banff#Blvd.” and suggests RETURN here. That is not what the user intended. She rejects the prediction and is invited to position the cursor correctly.

This is an example of an overgeneralization bug. The prior context “Blvd., #” and the posterior context “N.W., #” are recorded as negative examples with state S1 of the program. These will prevent S1 from matching a position with either

### Figure 5. Program created from the trace

| Action | Attributes |
| :--- | :--- | :--- | :--- |
| | ...... context ...... | ...... distance ...... | ...... position ...... | |
| | before after | chars words lines | word line para file | |
| S0 start | | | |
| S1 click | [c]*,= [a]* | 0 | beg mid mid mid |
| S2 type RETURN | | | |
| S3 select '284-4983' | | | |
| S4 type RETURN | | | |
| S5 stop | | | |

of these contexts in future. Also, the context of the correct position indicated by the user is merged with that specified in the state, using the previously-described string generalization procedure, to ensure that the correct position will indeed be chosen in the future. In this case the position's prior and posterior contexts are "N.W., n" and "Calgary, n" which already match the patterns "[character]", "n" and "[character] *" respectively that are stored with the state. (The current system is blind to other negative examples that may occur prior to the target position specified by the user. Again, it may be better to undo and re-execute the program step to identify bugs early.)

The program continues by predicting correctly the RETURN character following "Calgary, n". This leaves it in state S2. Now it fails to identify a position for either of S2's successors, states S1 and S3. Because the pattern in S3, "284-4983", is specific, it is temporarily generalized up one level of the character-class hierarchy, to "(digit) *(op) [digit] *", and a match is sought again. This does indeed find the "229-4567" at the end of the second line of the task, and so the program predicts that this item will be selected. (If a match had not been found, the pattern "[digit] *(op) [digit] *" would have been generalized further, to "[alphanumeric] *(non-alphanumeric) [alphanumeric] *", and so on.) When the user accepts this prediction, the select action of state S3 is gener-

### Figure 6. Generalizing trace elements T1, T3, and T5 into program step S1

| Action | Attributes |
| :--- | :--- | :--- | :--- |
| | ..... context ..... | ..... distance ..... | ..... position ..... | |
| | before after | chars words lines | word line para file | |
| T1 click | Bix... 2416 | +10 +2 0 | beg mid mid mid |
| T2 click | N.W.,... Calgary | +19 +4 0 | beg mid mid mid |
| T3 click | Calgary... T2M | +9 -1 0 | beg mid mid mid |
| S1 click | [c]... [a]* | 0 | beg mid mid mid |

alized to "2[digit]* -4[digit]*" to accommodate the two patterns it has actually been applied to.

On the third and subsequent blocks of text up to the fifth, the system predicts all actions correctly. However, on the "Helen&Binnie" line, where the telephone number "(405) 220-6578" has a different format, it selects just "220-6578" and predicts a cut action. The user rejects this action and selects the whole string "(405) 220-6578". Then the string generalization algorithm is re-invoked to generalize the pattern, which was previously "2[digit]* -[digit]*", to "[character]* 2[digit]* -[digit]*".

On the sixth block, RETURN is predicted immediately prior to "S.E., a", because only "N.W., a" is stored as a negative example. When the user rejects this prediction and indicates the correct position for the click action, the system generalizes the negative example pattern to match "S.E., a" too.

## Evaluation

The program was tested on the tasks of Figures 1-3. Despite the fact that many components had been implemented in a simplistic manner, it performed well on all tasks. However, the tasks were used when developing and debugging the program, so this should not be construed as a proper test of the program's competence. Table 1 summarizes the results.

On the address-list task (Figure 1), manual execution of the procedure on the first block resulted in a trace of 8 steps (Figure 4), which was used to form a 6-node procedure (Figure 5). Execution of this procedure on the second block resulted in 10 editing actions, 9 of which corresponded to predictions accepted by the user. A position selection and corresponding action are both presented to-
