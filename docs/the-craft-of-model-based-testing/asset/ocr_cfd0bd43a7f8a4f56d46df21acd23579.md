![](bbox=[0.18, 0.11, 0.8, 0.29])

Figure 9.6 Symbols used in activity diagrams.

classes that perform activities. Figure 9.6 shows the symbols used in UML activity diagrams.

There are two conventions for activity diagrams: horizontal and vertical. In the horizontal version, an activity begins with an initial state in the upper left corner of the diagram, and generally proceeds from left to right, as in (western) reading style. The vertical style is more common when partitions (swim lanes) are used to designate either classes or agents that support the use case.

The symbol set suggests, correctly so, that activity diagrams are extensions of the basic idea of flowcharts to an object-oriented paradigm. The main difference is the use of the transition symbol, which acts almost like a Petri net transition. The fork and join possibilities refer to transitions having, respectively, several outputs and several inputs. More specifically, a forked transition corresponds exactly to the Petri net synchronized start, and a joined transition corresponds exactly to the Petri net synchronized stop (see Chapter 5). Figure 9.6 shows an activity chart for the Windsheild Wiper use case described earlier.

Because activity diagrams are “object-oriented flowcharts,” they inevitably have all the limitations of ordinary flowcharts. They do not express events well (in Figure 9.7, we use an action state to indicate that an event causes a change in lever position). The fact that they only show one sequence is not a limitation, because they are intentionally at the single use case level.

# 9.1.3 Statechart Diagrams

Statecharts, and their special case, finite state machines, are the control model central to UML 2.5. A Statechart is developed for each class, and therefore summarizes how a class participates in overall system behavior. One fundamental problem: there is no general way to compose Statecharts into larger Statecharts that represent behavior at the scope of two or more classes.

Several UML Statechart symbols (see Figure 9.8) are identical to those used in UML activity charts—this is deliberate. Personally, I do not see much use for