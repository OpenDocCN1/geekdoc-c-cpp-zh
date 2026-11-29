
![](img/0bb58a0bf8cd9ce396869b1f2d921360_186_0.png)

### Fig. 5.2 Sequence structure activity diagram.

An activity diagram models the workflow (also called the activity) of a portion of a software system. Such workflows may include a portion of an algorithm, like the sequence structure in Fig. 5.2. Activity diagrams are composed of symbols, such as action-state symbols (rectangles with their left and right sides replaced with outward arcs), diamonds and small circles. These symbols are connected by transition arrows, which represent the flow of the activity—that is, the order in which the actions should occur.

Like pseudocode, activity diagrams help you develop and represent algorithms. Activity diagrams clearly show how control structures operate. We use the UML in this chapter and the next to show the flow of control in control statements.

Consider the sequence-structure activity diagram in Fig. 5.2. It contains two action states, each containing an action expression—for example, “add grade to total” or “add 1 to counter”—that specifies a particular action to perform. The arrows in the activity diagram represent transitions, which indicate the order in which the actions represented by the action states occur. The portion of the app that implements the activities illustrated in Fig. 5.2 adds grade to total, then adds 1 to counter.

The solid circle at the top of the activity diagram represents the initial state—the beginning of the workflow before the app performs the modeled actions. The solid circle surrounded by a hollow circle at the bottom of the diagram represents the final state—the end of the workflow after the app performs its actions.

Figure 5.2 also includes rectangles with the upper-right corners folded over. These are UML notes (like comments in C#) that describe the purpose of symbols in the diagram. Figure 5.2 uses UML notes to show the C# code associated with each action state. A dotted line connects each note with the element that the note describes. Activity diagrams normally do not show the C# code that implements the activity. We do this here to illustrate how the diagram relates to C# code.

## 5.4.2 Selection Statements

C# has three types of selection structures, which from this point forward we shall refer to as selection statements. The if statement performs (selects) an action if a condition is true or skips the action if the condition is false. The if...else statement performs an action if a condition is true and performs a different action if the condition is false. The switch statement (Chapter 6) performs one of many different actions, depending on the value of an expression.

The if statement is called a single-selection statement because it selects or ignores a single action (or, as we’ll soon see, a single group of actions). The if...else statement is called a double-selection statement because it selects between two different actions (or groups of actions). The switch statement is called a multiple-selection statement because it selects among many different actions (or groups of actions).

## 5.4 Iteration Statements

C# provides four iteration statements (sometimes called repetition statements or looping statements) that enable programs to perform statements repeatedly as long as a condition (called the loop-continuation condition) remains true. The iteration statements are the while, do...while, for and foreach statements (Chapter 6 presents the do...while and for statements. Chapter 8 discusses the foreach statement.) The while, for and foreach statements perform the action (or group of actions) in their bodies zero or more times—if the loop-continuation condition is initially false, the action (or group of actions) will not execute. The do...while statement performs the action (or group of actions) in its body one or more times. The words if, else, switch, while, do, for and foreach are C# keywords.

## 5.4 Summary of Control Statements

C# has only three kinds of control statements: the sequence, selection (three types) and iteration (four types). Every app is formed by combining as many of these statements as is appropriate for the algorithm the app implements. We can model each control statement as an activity diagram. Like Fig. 5.2, each diagram contains an initial state and a final state that represent a control statement’s entry point and exit point, respectively. Single-entry/single-exit control statements make it easy to build programs—we simply connect the exit point of one to the entry point of the next. We call this control-statement stacking. We’ll learn that there’s only one other way in which control statements may be connected—control-statement nesting—in which one control statement appears inside another. Thus, algorithms in C# apps are constructed from only three kinds of control statements, combined in only two ways. This is the essence of simplicity.

## 5.5 if Single-Selection Statement

We introduced the if single-selection statement briefly in Section 3.9. Apps use selection statements to choose among alternative courses of action. For example, suppose that the passing grade on an exam is 60. The pseudocode statement

```
If student's grade is greater than or equal to 60
Display "Passed"
```

represents an if statement that determines whether the condition “student’s grade is greater than or equal to 60” is true. If so, “Passed” is displayed, and the next pseudocode statement in order is “performed.” (Remember, pseudocode is not a real programming language.) If the condition is false, the Display statement is ignored, and the next pseudocode statement in order is performed. The indentation of the second line of this selection statement is optional, but recommended, because it emphasizes the inherent structure of structured programs.

The preceding pseudocode if statement may be written in C# as

```
if (studentGrade >= 60)
{
    Console.WriteLine("Passed");
}
```

The C# code corresponds closely to the pseudocode. This is one of the characteristics of pseudocode that makes it such a useful app-development tool.

### bool Simple Type

You saw in Chapter 3 that decisions can be based on conditions containing relational or equality operators. Already, a decision can be based on any expression that evaluates to true or false. C# provides the simple type bool for Boolean variables that can hold only the values true and false—each of these is a C# keyword.

### UML Activity Diagram for an if Statement

Figure 5.3 illustrates the single-selection if statement. This figure contains the most important symbol in an activity diagram—the diamond, or decision symbol, which indicates that a decision is to be made. The workflow continues along a path determined by the symbol's associated guard conditions, which can be true or false. Each transition arrow emerging from a decision symbol has a guard condition specified in square brackets next to the arrow. If a guard condition is true, the workflow enters the action state to which the transition arrow points. In Fig. 5.3, if the student's grade is greater than or equal to 60, the app displays "Passed," then transitions to the final state of this activity. If the grade is less than 60, the app immediately transitions to the final state without displaying a message.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_188_0.png)

### Fig. 5.3 | if single-selection statement UML activity diagram.

The if statement is a single-entry/single-exit control statement. We'll see that the activity diagrams for the remaining control statements also contain initial states, transition arrows, action states that indicate actions to perform, decision symbols (with associated guard conditions) that indicate decisions to be made, and final states.

## 5.6 if...else Double-Selection Statement

The if single-selection statement performs an indicated action only when the condition is true; otherwise, the action is skipped. The if...else double-selection statement allows you to specify an action to perform when the condition is true and a different action when the condition is false. For example, the pseudocode statement
