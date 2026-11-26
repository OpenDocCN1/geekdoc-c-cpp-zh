though we try to stick on the rules of structured programming. In particular, statements as break, continue and switch are subjects of discussion as to whether or not they can be used in a structured program. We do not enter this discussion, but rather avoid their use.

# ## 4.2 Taking a decision

The selection structure identified by the Böhm-Jacopini theorem makes a part of code to be executed depending on the truth value of a proposition. Let us call \( I_a \) and \( I_b \) two groups of mutually exclusive statements, and \( C \) the proposition which needs to be checked. The control structure can be symbolically represented by the flow charts of Figure 4.2 (a).

![](bbox=[0.15, 0.39, 0.85, 0.58])

Fig. 4.2 (a) The general selection structure. (b) A simple selection structure, obtained from the fundamental one by substituting the \( I_b \) statement with the empty statement.

The program starts with the \( I_1 \) statement. Next, the truth value of the proposition \( C \) is evaluated: if it is true the group of statements \( I_a \) is executed, otherwise the block \( I_b \) is executed. At the end of the execution of one or the other set of instructions, the program continues by executing the statements \( I_2 \). The flow chart of Figure 4.2 (a) can be informally translated into: if \( C \) is true, execute \( I_a \), otherwise execute \( I_b \).

The structure 4.2 (a) is the fundamental one, from which all others can easily be generated. For example, under some circumstances, the set of statements \( I_b \) is empty. In this case a more simple selection structure, not containing any alternatives, is generated, as the one shown in 4.2 (b). In this case the program starts by executing the statements \( I_1 \) and then evaluates the proposition \( C \). If it results to be true, the commands in \( I_a \) are executed before the statements \( I_2 \) are executed. Otherwise, \( I_2 \) is executed