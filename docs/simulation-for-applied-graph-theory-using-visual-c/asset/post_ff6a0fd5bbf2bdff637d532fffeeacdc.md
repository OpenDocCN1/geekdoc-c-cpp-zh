
Different results are produced from different input values, and the results can be used to test the effectiveness of the simulation model.

Code8B illustrates static simulation using four processors that are assumed to be interconnected with each other. The task graph has communication costs whose values from one to four units are determined randomly. The nodes are created by the user through the left clicks of the mouse while the edges are drawn through right clicks. The arrow in an edge denotes the partial order for the precedence relationship between the two tasks, the tail, and its head.

Figure 8.12 shows the output from Code8B. It consists of the drawing area, a Gantt chart for displaying the task bars, and a list view window for disclosing detailed information about the assigned tasks. There are two buttons called Task Scheduler and New Graph. Task Scheduler activates the processing of tasks by reading the information from the task graph and applies the rules of scheduling to produce the output. New Graph refreshes the graph by clearing the drawing area for a new graph.

The input from Code8B is a complete task graph drawn in a drawing area. The first input is produced when the user creates a node through the left click of the mouse. A task is drawn as a small rectangle with the task number and its length. The length of the task is a value from one to nine units, determined randomly. The second input is the directed edge that is produced when the user right-clicks on two tasks consecutively using the mouse. The task start time for execution is at the tail node and ends at the head node, but their actual execution times are determined in the overall schedule.

| Task | PE | Len | AST | CT |
|---|---|---|---|---|
| 1 | 2 | 2 | 0 | 2 |
| 2 | 2 | 4 | 0 | 4 |
| 3 | 3 | 5 | 0 | 5 |
| 4 | 3 | 5 | 6 | 11 |
| 5 | 4 | 4 | 7 | 11 |
| 6 | 4 | 1 | 7 | 8 |
| 7 | 3 | 3 | 4 | 12 |
| 8 | 4 | 3 | 11 | 14 |
| 9 | 4 | 1 | 11 | 12 |
| 10 | 3 | 3 | 17 | 20 |
| 11 | 3 | 4 | 3 | 17 |
| 12 | 2 | 2 | 18 | 20 |
| 13 | 3 | 3 | 21 | 24 |
| 14 | 3 | 1 | 21 | 22 |
| 15 | 2 | 5 | 24 | 29 |
| 16 | 3 | 3 | 26 | 29 |
| 17 | 3 | 3 | 27 | 30 |

![](img/a8606142bc4a7ea7790e3e66c279b754_270_0.png)

FIGURE 8.12 Output from Code8B showing the mapping of 17 tasks on four processors.

When the Task Scheduler button is pressed. The communication cost from the precedence relationship is also determined randomly whose value is from one to five time units.

The input in the drawing area displays the task graph with complete information on the length of each node, the precedence relationship between the tasks, and the communication costs incurred. This visual display represents a structured way of understanding the features of a task graph. In adding values to this facility, the user can modify the program by providing other features such as allowing direct input to the length of the tasks and communication costs between the tasks instead of the generated random numbers.

The output from scheduling is shown as a Gantt chart and a table that displays detailed information about the assigned tasks. In Figure 8.12, there are 17 tasks and 31 directed edges in the task graph. The graph has its roots at \(v_2\), \(v_2\), and \(v_5\). The Gantt chart and the information on the assigned tasks are computed using the greedy algorithm once the Task Scheduler button is pressed. The Gantt chart provides the graphical display of each assigned task by displaying their actual start and end execution times. The schedule has the makespan value of 30 units with \(P_1\) having the most number of tasks at nine. The results can be improved further by modifying the codes to achieve another objective such as even distribution of the workload between the processors. We leave it to the reader to continue from this program.

The list view window displays detailed information about the assigned tasks. The information includes the task lengths, the actual start and ending execution times, the predecessor tasks and their communication costs, the priority order from sorting, and the assigned processor number.

Code8B has a single class called CCode8B. The source files are Code8B.h and Code8B.cpp. The tasks and processors in this project are represented by structures called NODE and MACHINE, respectively. These two structures define the properties of their respective members as variables and objects.

In NODE, tasks are represented by the array v. A task is created through the left click of the mouse. Its Windows position in the drawing area is recorded as WHome while its corresponding Cartesian coordinates is CHome. When assigned to a processor, the task has the actual starting time ast and completion time act that gives the difference as its length len. In waiting for assignment to the processor, a task has low ready time lrt and high ready time hrt. The maximum path magnitude for the task is pmm, which is computed in order to determine its position from the root of the graph. The sorted value according to the colevel is sort. The predecessors of a task is marked as pre while the communication costs involved for data transfer from the predecessors is preCom. The assigned processor for the task is aPE.

MACHINE defines the structure for the processors. A processor PE is displayed in the Gantt chart with coordinates given by WHome. The tasks assigned to each processor are marked as the array v. The processor marks the time it is going to be available for the next task as prt. The length of the task under execution is pel.

Table 8.2 lists some of the most important global variables, objects, and constants in Code8B. A task is created through the left click of the mouse while two consecutive right clicks produce a directed edge. The number of tasks is n with N as its maximum. The drawing area has WHome and WEnd as its top-left and bottom-right locations, respectively. The points have CHome and CEnd as their corresponding Cartesian coordinates.

A task is drawn as a small rectangle in the drawing area through the left click of the mouse. A directed edge is drawn from two consecutive right clicks marked as pt1 and

| Variable | Type | Description |
|---|---|---|
| INGraph | CButton | The new graph button |
| CHome, CEnd | PT | Cartesian top left and bottom right of the drawing area |
| n | int | Number of nodes in the graph with maximum N |
| pt1, pt2 | CPoint | First and second node from right clicks of the mouse |
| RButtonFlag | int | Flag value from right click of the mouse |
| table | CListCtrl | Table for displaying the assigned task information |
| TSbutton | CButton | The scheduler button |
| WHome, WEnd | CPoint | Windows top left and bottom right of the drawing area |

pt2. Before drawing the directed edge, a control flag called RButtonFlag changes its value, with RButtonFlag = 0 denoting no activity, RButtonFlag = 1 indicating the first node, and RButtonFlag = 2 as the second node that then draws the line.

TSbutton starts the scheduling process by calling all the related functions in the program. A press of the button computes the schedule by reading the information of the tasks in the task graph, mapping them to the processors, and then displaying the results. The other object called table creates a list view table for displaying detailed information about the assigned tasks.

The functions in Code8B are summarized in Figure 8.13. The constructor creates the main window and the buttons as well as initializing some variable and object values. This is followed by control of the whole program through five events: initial display through OnPaint(), left click of the mouse through OnLButtonDown(), right click of the mouse through OnRButtonDown(), and two buttons.

The initial display consists of two buttons, a graph drawing area, and the Gantt chart area. The drawing area serves as the input for the program. A task graph is produced from the nodes and directed edges through the left and right clicks of the mouse, respectively. The left click also sets the initial values of the task: the start time, completion time, its predecessor tasks, and status. Two consecutive right clicks on two nodes create the precedence relationship between the two tasks. The tail node becomes the predecessor task of the head node. Communication cost is then added to the edge, and this value between one to five units is generated randomly.

A graph is considered completely drawn and ready for execution when the Task Scheduler button is pressed. The button serves as another event that is handled by OnCompute(). This function is the main engine in this program as it manages the whole task scheduling process by calling four functions, as follows:

- PMM() to read the graph values and compute the maximum path magnitude of each task
- PreScheduler(), which sorts the tasks according to the maximum path magnitude values
- Scheduler(), which assigns tasks to processors according to the sorted maximum path magnitude values and displays the results as a Gantt chart
- ShowTable(), which displays detailed information of the assigned tasks
