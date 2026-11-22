maintenance tasks to inexperienced programmers and not supervising them closely. The undocumented code of the artifact may be only partially comprehensible to an experienced programmer. How much worse, then, is the situation when the maintenance programmer is inexperienced.

To see the sorts of problems that can arise, consider the variable xCoordinateOfPosition-OfRobotArm. Such a variable name undoubtedly is self-documenting in every sense of the word, but few programmers are prepared to use a 31-character variable name, especially if that name is used frequently. Instead, a shorter name is used, xCoord, for example. The reasoning behind this is that if the entire code artifact deals with the movement of the arm of a robot, xCoord can refer only to the x coordinate of the position of the arm of the robot. Although that argument holds water within the context of the development process, it is not necessarily true for postdelivery maintenance. The maintenance programmer may not have sufficient knowledge of the product as a whole to realize that, within this code artifact, xCoord refers to the arm of the robot or may not have the necessary documentation to understand the workings of the code artifact. The way to avoid this sort of problem is to insist that every variable name be explained at the beginning of the code artifact, in the prologue comments. If this rule is followed, the maintenance programmer quickly will understand that variable xCoord is used for the x coordinate of the position of the robot arm.

Prologue comments are mandatory in every code artifact. The minimum information that must be provided at the top of every code artifact is listed in Figure 15.1.

Even if a code artifact is clearly written, it is unreasonable to expect someone to have to read every line to understand what the code artifact does and how it does it. Prologue comments make it easy for others to understand the key points. Only a member of the SQA group or a maintenance programmer modifying a specific code artifact should be expected to have to read every line of that code artifact.

**FIGURE 15.1 Minimal prologue comments for a code artifact.**

| Item |
| :--- |
| The name of the code artifact |
| A brief description of what the code artifact does |
| The programmer's name |
| The date the code artifact was coded |
| The date the code artifact was approved |
| The name of the person who approved the code artifact |
| The arguments of the code artifact |
| A list of the name of each variable of the code artifact, preferably in alphabetical order, and a brief description of its use |
| The names of any files accessed by this code artifact |
| The names of any files changed by this code artifact |
| Input-output, if any |
| Error-handling capabilities |
| The name of the file containing test data (to be used later for regression testing) |
| A list of each modification made to the code artifact, the date the modification was made, and who approved the modification |
| Any known faults |