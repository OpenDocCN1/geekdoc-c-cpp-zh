
Figure 4. The copy operation. The attributes on the files set icon indicate the inferences the system made: all copied files have a name of the form <n1>.tex.

![](img/51caaf34f55bf35295cd6b52b928f8ff_442_0.png)

Figure 5. After the user drags (moves) the copies to the backup folder, the second panel appears. Notice that in the script the set of copies icon has moved from the papers folder to the backup folder, reflecting the changes the user sees in the actual interface.

![](img/51caaf34f55bf35295cd6b52b928f8ff_442_1.png)

stration. The first panel (Figure 4) appears after the user opens the "papers" folder, selects all those files to be copied and copies them. Notice that the copy operation is represented with only one panel. This is because the prologue for the copy operation provides no extra information than the epilogue already provides. Therefore, the first panel is redundant and is omitted. This is an example of a heuristic to make the visual representations concise.

After the user moves the copies by clicking on them and dragging them to the "backup" folder, the new panel in Figure 5 appears depicting the move. Only one panel is added to illustrate the move, since the epilogue of the copy contains the prologue of the move operation. Finally, the user selects all the copies and compresses them. Figure 6 shows the completed program.

## Benefits of this Representation

The visual language representation provides a familiar and concrete representation of the program code as well as immediate and easy to recognize feedback to the user. It has several advantages.

![](img/51caaf34f55bf35295cd6b52b928f8ff_443_0.png)

Figure 6. The completed script. The compress operation is represented by the difference in height of the icons for the copies and the difference in name for the copies in the second and third panels. This difference is similar to the change in appearance of the icons for the real files that the user would see in the actual interface: in the actual interface, the compress operation replaces a file's icon with a shorter icon and appends a '.Z' to its name.

Using icons to represent data minimizes the use of explicit variables and assignment statements. This makes programs more concrete. In addition, data icons are very similar in appearance to the desktop objects they represent. Languages that represent data as closely as possible to the real objects are easier to understand [Hutchins 86].

Similarly, operation representations are easy to understand because the changes in objects in a program mirror the changes in the actual desktop objects when the operations are executed. Also, by representing operations in this familiar way, users do not need to learn special ``code'' or languages to understand a program. In essence, programs become symbolic representations of changes to data over time.

Finally, the use of attributes and set objects also helps to minimize the use of traditional control structures, such as loops and conditionals. Experience has shown that novices often have difficulty understanding these types of program constructs.

## Conclusion

We have presented a novel design for a visual language to serve as both the form of feedback and the representation of program code for a PBD system in a visual shell domain. The language incorporates some of the same principles of cognition that have made spreadsheets so successful: the use of familiar, concrete representation and the use of immediate feedback [Lewis 87]. Initial reaction to the language has been positive.

Currently, the language is being implemented as part of the PURSUIT (Modugno 93) interface. Using this prototype, we are exploring heuristics, such as when to omit prologue panels and when to combine concise operations into a single panel, to make the visual representation more concise. In order to allow for more general programs, we have designed representations of control constructs such as explicit loops and conditionals. We are also extending the language to include representations of other objects, such as dialog boxes, windows and menus. Because we would like the visual language to include representations of utilities that users may add to the system, we have designed a simple declarative language for specifying the graphical representations of operations. This enables the visual language to be extended easily. Finally, in order to allow the user to change or update a script, we are designing a graphical editor for the visual language.

## Acknowledgments

This work is supported by NSF grant number IRI-9020089. The first author is also funded by a grant from the Fannie and John Hertz Foundation.

## PBD Invocation Techniques:
A Review and Proposal

David S. Kosbie
and
Brad A. Myers

### Introduction

The other chapters in this book describe a great diversity of PBD systems. These apply PBD technology to such varied problems as macro creation, picture neatening, widget building, and general-purpose programming. Together they indicate the potential power and relevance of PBD to most end-user tasks. While it is true that these systems use many different and seemingly incongruent paradigms, most in fact share a common structure:

- **Program Creation:** By some *demonstrational* technique, the end user creates a *program* (or a *script*). The term “program,” as used in this chapter, does not refer to the abstract procedure that the end user demonstrates, but the concrete internal representation that the PBD system generates. This program may never be displayed to the user. It may not even have an explicit symbolic representation! However, at some level, it *must* exist. After all, PBD is Programming by Demonstration, and what is programming without a program?

- **Program Invocation:** Once created, the program must be *invoked*. That is, the PBD system must determine that the program should be *executed*. Often, this is in response to an explicit end-user action, but this need not be the case. For instance, the PBD system might automatically invoke programs whenever it infers that it is appropriate. Nevertheless, some invocation technique must exist — otherwise, of what use is the program?

- Program Execution: In this final step, the PBD system must effect the changes which it inferred from the end user's demonstration during program creation (that is, it must "run" the program).

To date, researchers have focused mainly on program creation. Thus, while their systems exhibit an impressive array of distinctive and useful creation techniques, most also use simplistic invocation mechanisms. A notable exception is Richard Potter's work on invocation, both in his Triggers system and his notion of "Just-in-Time" programming (Chapters 17 and 27). Nevertheless, there is evidence that a shift in priorities, giving more serious consideration to the invocation phase, might reap significant rewards for the entire PBD field. To demonstrate this point, we propose two new techniques:

- Generalized Event-Based Invocation; and

- Program Invocation by Demonstration.

These techniques, which are being pursued as part of the KATIE project [Kosbie 93], should significantly empower PBD systems. By reviewing what techniques are presently used, and proposing exciting new alternatives, this chapter is intended to focus the research community on the importance of PBD invocation.

The invocation techniques used by current systems can be divided into those which are event-based and those which are not. Although the majority of systems — including virtually all commercial systems — strictly use event-based methods, the non-event-based methods are currently more interesting and sophisticated. Whether they are more powerful, however, has yet to be established. The remainder of this section details the various approaches.

## Event-Based Techniques

Event-based invocation techniques invoke a program in response to a particular event, such as a keystroke. This class is actually a collection of many ad hoc techniques, including invoking a program in response to:
