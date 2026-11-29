# The Architect as Policeman: An Anti-Pattern

Proactive architectural leadership is important. There is an alternate approach that is, unfortunately, a common architectural practice that ought to be avoided. In this alternate approach, architects police the design without leading it. The design is worked out collaboratively by the development teams—none of which is responsible for the overall business process and systems architecture. Only after the design has started to get it is reviewed by the architects. The problem with this model is that any changes suggested by the architects at this point require rework on the part of the development teams. As we shall see in a moment, this rework can easily double the duration of a complex project. The policeman approach is thus to be avoided.

# The Project Charter

The project charter can have a significant impact on the success of the project. This charter should address three key issues:

+   1. Quantifying business expectations
+   2. Establishing cost and schedule expectations
+   3. Quantifying business process risk

# Quantifying Business Expectations

It is good practice to challenge the business to quantify their expectations regarding the project. Ask them directly how they are going to measure success. The answer brings focus to the design effort and can radically alter the architecture.

Consider a project that seeks to improve the productivity of the people involved in the business process. But by how much? A 5% productivity improvement requires automating some of the busywork that consumes people’s time. A 50% productivity improvement will require automating half the work that people currently do. A 95% productivity improvement calls for completely automating the process and using the few remaining people for exception handling.

As this illustrates, the quantification of expectations can have a significant impact on the approach taken to the architecture and design. Consequently, it is a good practice to not only quantify the expectations but also build the measurements into the revised business process. The