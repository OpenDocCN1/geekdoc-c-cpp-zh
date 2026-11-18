Abstract factory patterns [6] can separate classes based on a set of static and dynamic elements that typically evolve from a series of similar cases. Therefore, the RPG in this work uses an abstract factory pattern to generate various careers, equipment, weapons, and skills. If a system contains no appropriate management method for managing various strategies, the code becomes disordered and difficult to maintain; strategy patterns can solve such design problems. During database access, Strategy patterns [9] are used to design various database access strategies. This study used the design structure matrix (DSM) to analyze RPG design models with and without design patterns.

The remainder of this paper is organized as follows: Section 2 presents the background knowledge of the DSM. Section 3 describes the DSM analysis by presenting the design patterns applied during the development of RPG software. Finally, Section 4 summarizes the results.

# 2 Background Knowledge

The DSM [1] can be used to design, manage, and optimize the design of complex systems, such as allocating a large number of staff or organizing activities for a trip. The DSM is typically represented using a square, expressing N nodes as vectors. Each pair of nodes exhibits three basic relationships: parallel, sequential, and coupled (Fig. 1).

| Relationship | Parallel | Sequential | Coupled |
|---|---|---|---|
| Graph Representation | → A → (top), → B → (bottom) | ↔ A ↔ B ↔ | ↔ A ↔ B ↔ (with loops) |
| DSM Representation | \| \| A \| B \|\n\| A \| \| \|\n\| B \| \| \| | \| \| A \| B \|\n\| A \| \| \|\n\| B \| X \| \| | \| \| A \| B \|\n\| A \| \| X \|\n\| B \| X \| \| |

Fig. 1. DSM configurations

The DSM possesses two main advantages: First, it can highlight the relationships between the components of large systems and the related data. Second, it is suitable for matrix-based analysis techniques, which can be used to improve the system's architecture. Analysis of DSM enables people to understand how to manage complex systems, display message exchanges, and task sequences. In addition, DSM analysis helps teams to streamline processes based on various information exchanges or inter-dependence activities.

The purpose of DSM partitioning is to reduce DSM elements in feedback, such as activity-based DSM [2]. For example, in arranged scheduling, if preconditions are