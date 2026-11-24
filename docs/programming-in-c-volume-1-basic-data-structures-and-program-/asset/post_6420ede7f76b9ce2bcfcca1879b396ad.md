
- Basic washing program
- Medium load
- Settings:
  - Medium water level
  - Soak for 20 minutes
  - Wash for 20 minutes
  - Rinse once for 5 minutes
  - Spin-dry for 3 minutes

Each step is executed in an order that is decided by logical relations between them

Figure 1.8: Washing case 1.

- Start
- Medium water level
- Soak
- Wash
- Rinse
- Spin-dry
- End

Figure 1.9: Flow of washing process with sequential structure.

not working smoothly, so he immediately called his wife for help. He was then told that this washing program was designed for a medium load of clothes and was not suitable for a large load.

The water level needs to be adjusted according to the clothes load. In this case, we need to set up water level after determining the amount of clothes as shown in Figure 1.10. We should choose a high water level for a large load. Otherwise, we use a medium level, after which we continue with our basic washing program.

Mr. Brown drew a new flowchart (Figure 1.11), which was more intuitive. He used different configurations for different clothes loads. Such flow where a decision needs to be made is called “branch structure”. Note that the decision condition is put in a diamond symbol to make it more noticeable. The diamond symbol means a decision in the flowchart drawing standard.

![](img/772f8aeccce60322b21dbce7b9119810_35_0.png)

Figure 1.10: Washing case 2.

![](img/772f8aeccce60322b21dbce7b9119810_35_1.png)

Figure 1.11: Flow of washing process with a branch structure.

Thinking about the problem caused by clothes load, Mr. Brown realized that there should be another water level option for a small load. He later found that it did exist after investigating the washing machine.

The complete flow of setting up water level is shown in Figure 1.12. If the clothes load is small, we choose the low water level; if medium, we choose the medium level; and if large, we choose the high level.

Mr. Brown then drew the multiple branch structure flowchart based on his wife's description as illustrated in Figure 1.13. This is a branch structure with three branches. Note that the clothes load is represented as a rectangle instead of a diamond as the diamond symbol is only used when there are two branches in a decision. More details are covered in the discussion of the selection structure.

### 1.1.3.3 Loop structure

Mr. Brown started to feel curious and started to investigate the washing machine as if he was experimenting. He noticed that the washing machine could not rinse properly with a huge load of clothes. This time he decided to solve the problem without calling

Consider all clothes load situations
Settings:
- If small load
  Choose low water level
- If medium load
  Choose medium water level
- If large load
  Choose high water level
Continue the basic washing program

Figure 1.12: Washing case 2 with multiple branches.

![](img/772f8aeccce60322b21dbce7b9119810_36_0.png)

Figure 1.13: Flow of washing process with multiple branch structures.

Mrs. Brown for help. It seemed that he should increase the number of rinses in the washing program. He then checked the machine and pressed the “Rinse” button one more time. It turned out that the clothes were rinsed again. The case of multiple rinses is shown in Figure 1.14, where Mr. Brown increased the number of rinses to three without changing the rest of the washing program.

However, the way three rinses are expressed in the flow shown in Figure 1.15 seems cumbersome. It will be worse if we have even more rinses. Can we make any improvements?

Washing case 3
If we want to rinse thoroughly. Settings:
- Water level settings
- Soak
- Wash
- Rinse 3 times
- Spin-dry

Figure 1.14: Washing case 3.

- Water level settings
- Soak
- Wash
- Rinse
- Rinse
- Rinse
- Spin-dry
- End

Refinement of incomplete rinsing when clothes load is large
Can we use a better way to express 3 rinses?

Figure 1.15: Flow of washing program with three rinses.

The refined flow is shown in Figure 1.16. The machine continues rinsing if it has not rinsed a preset number of times. Otherwise, it proceeds to execute other steps. A flow with steps that may be repeatedly executed is said to have a loop structure.

Washing case 3
Loop structure
If we want to rinse thoroughly. Settings:
- Water level settings
- Soak
- Wash
- Rinse 3 times
- Spin-dry
- Soak
- Wash
- Rinse 3 times?
- Y
- N
- Rinse
- Spin-dry
- End
- Has repeated operations

Figure 1.16: Flow of washing process with the loop structure.

### 1.1.3.4 Logical structure of flows

Based on these examples, the basic logical structure of flows is summarized in Figure 1.17. A flow structure is the logical structure of the execution of each step. If there is no decision to be made, it is a sequential structure; if there is a decision but no repetition, it is a branch structure; otherwise, it is a loop structure with both decision and repetition.

![](img/772f8aeccce60322b21dbce7b9119810_38_0.png)

Figure 1.17: Basic logical structure of flows.

Sequential structure, branch structure, and loop structure are the three fundamental structures of programs. It has been proven in practice that any flow, no matter how complex it is, can be constructed by these three basic structures as shown in Figure 1.18. It is similar to how the three primary colors can be combined to produce a gamut of colors. They can also be nested to generate programs that are called “structured programs.”

![](img/772f8aeccce60322b21dbce7b9119810_38_1.png)

Figure 1.18: Fundamental structures of programs.

### 1.1.3.5 Expression of basic flow structures

Now we can summarize expressions of basic flow structures.

The sequential structure consists of several steps that are executed in order. It is the simplest and most fundamental structure that every algorithm has. To express a sequential structure, simply list the operations in time order. The rectangle symbol in flowcharts means “Process” and it represents operations as shown in Figure 1.19.

![](img/772f8aeccce60322b21dbce7b9119810_39_0.png)

The branch structure tests a preset condition and controls the flow based on the result as shown in Figure 1.20. In flowcharts, we put the condition into a diamond symbol. The flow enters different branches based on whether the condition is evaluated to be true or not. If true, the condition is met, the operation set A is executed (herein the operation set means a set or series of operations); otherwise, the condition is not met and operation set B is executed. We need to pay attention to the indentation of curly brackets when using pseudo code representation.

![](img/772f8aeccce60322b21dbce7b9119810_39_1.png)

The loop structure contains steps that are executed repeatedly under certain conditions. There are two kinds of loop structures: while loops and do-while loops.

“While loops” test the loop condition first. If it is met, the operation set A is executed. Otherwise, the loop is terminated. In other words, it tests and executes as shown in Figure 1.21.

![](img/772f8aeccce60322b21dbce7b9119810_40_0.png)

```
while (condition)
{
Operation set A
}
```

Figure 1.21: Expression of while loop structure.

Do-while loops execute operation set A first and test loop condition when the operations are completed. If the condition is met, the operation set A is executed again. The loop would not be terminated until the condition is no longer satisfied. In other words, it executes and tests as shown in Figure 1.22.

![](img/772f8aeccce60322b21dbce7b9119810_40_1.png)

```
do
{
Operation set A
} while (condition)
```

Figure 1.22: Expression of do-while loop structure.

## 1.2 Concept of programs

In the previous section, we discussed methods, procedures humans use to solve practical problems, and how they are represented. Herein we examine how computers solve problems.

### 1.2.1 Automatic flows

We have discussed how to configure the washing process in the introduction of the concept of flows. Herein we are going to focus on how the washing machine runs. To use a washing machine, we set up the washing program and start it. The machine automatically completes the necessary operations as shown in Figure 1.23. A program is a flow that machines can execute automatically after we set up the steps. In fact, it is the computer program installed inside that enables washing machines to run automatically.

![](img/772f8aeccce60322b21dbce7b9119810_41_0.png)

Nowadays, it is quite convenient to buy tickets online. It is made possible by converting the process of purchasing through the ticket office into an automatic flow that computers can handle (Figure 1.24).

| Step | Description |
| :--- | :--- |
| Step 1 | Open the website |
| Step 2 | "Search", input trip date, destination, etc. |
| Step 3 | "Book", choose a train to book ticket |
| Step 4 | Log into system |
| Step 5 | Submit an order |
| Step 6 | Pay ticket fare online |
| Step 8 | Choose ticket collection method |

Figure 1.24: Flow of purchasing tickets online.

### 1.2.2 Concept of programs and programming languages

Based on the automatic flows mentioned, programs and programming languages can be formally defined as shown in Figure 1.25.
