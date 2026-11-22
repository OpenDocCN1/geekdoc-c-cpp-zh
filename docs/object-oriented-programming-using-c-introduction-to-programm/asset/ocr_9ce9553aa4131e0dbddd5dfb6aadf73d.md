Computer programs often seem smart because of their ability to use selections or make decisions. Consider a medical program that diagnoses your ailment based on a group of symptoms, or a program that determines correct speed and angle for a space-shuttle docking. Some programs make hundreds or thousands of decisions, but no matter how many decisions a program requires, each one is simply a yes-or-no decision. Computer circuitry consists of millions of tiny electronic switches, and the state of each is on or off. This means that every decision boils down to on or off, yes or no, 1 or 0.

In Chapter 1, you learned that structured programming allows three basic control structures—sequence, selection, and loop. In Chapter 2, you saw many sequences of instructions that evaluated expressions. In this chapter, you will explore the capabilities of the selection structure. In Chapter 4, you will become proficient in using program loops.

C++ lets you perform selections in a number of ways including using the if and if-else statements, the switch statement, and conditional operators. You can also combine decisions using the logical AND and OR.

# USING THE IF STATEMENT

# THE SINGLE-ALTERNATIVE if

Computer programs use the selection structure to choose one of two possible courses of action (and one of the courses of action might be no action).

The primary C++ selection structure statement used to perform a single-alternative selection is an if statement. One way to use an if is in a single-alternative selection—one in which an action takes place only when the result of the decision is true. It takes the form:

```
if (Boolean expression) action if true;
```

When you write an if statement, you use the keyword if, a Boolean expression within parentheses, and any statement that is the action that occurs if the Boolean expression is true. Figure 3-1 shows a diagram of the logic of the if statement. The diamond holds a true/false question and two paths emerge from the diamond. If the tested expression is true, the resulting action occurs, but if the tested expression is false, then no action takes place. Either way, when the if statement ends, the program logic continues on the same path.

![](bbox=[0.2, 0.73, 0.55, 0.9])

Figure 3-1 Flowchart diagram of an if statement