generally have a separate execution phase which can take place well after the macro has been created.

Chapter 8 (TELS) points out the practical value of designing for the incremental development and modification of programs. Given the great degree of inconsistency in real-world tasks that we consider “repetitive”, it can be very useful to allow for constant interaction between the user and the program, so that there is no clear distinction between creating a program and using and modifying it.

# Creating programs

The common element uniting the systems in this book is that users create programs through demonstration. A typical way to create a program is to turn on a recorder, as in Pygmalion, SmallStar, Rehearsal World, Mondrian and AIDE. The Predictive Calculator and Eager are a bit different in that they are always turned on, and they monitor for repetitive activity. Chimera has a graphical history that is always on, and that the user can view to select commands to convert into a program.

Several systems offer alternatives to recording. In Tourmaline, the user presents a previously-created style to the system. And in The Geometer’s Sketchpad, the user creates a program by making a geometric construction.

# Guiding the generalization process

In addition to performing demonstrations, users also communicate with the PBD system to guide the generalization process. In systems without inferencing, the user explicitly specifies all generalizations. Other systems try to infer the user’s intent, and the user provides information to guide the inference process. While the user is certainly an excellent source of information about user intent, the human-computer interaction must be handled carefully. Direct queries may be obtrusive, and furthermore, it may be difficult to pose questions in a manner that is comprehensible to the user. The systems in this book offer a variety of approaches to interacting with the user to create and verify inferences. Inferencing is typically used for two kinds of abstraction: creating data descriptions for objects, and adding program constructs such as loops and conditionals.

# Data descriptions

Whenever the user selects an object in a demonstration, the PBD system must determine why that particular object was selected, so that when the program is invoked in the future — in a different context — the appro-