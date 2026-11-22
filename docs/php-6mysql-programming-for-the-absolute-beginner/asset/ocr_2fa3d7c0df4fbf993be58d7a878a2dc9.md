# # Second Normal Form: Eliminate Redundancies

The official form of the second normal form is just as inspiring as the first normal form:

A table is in second normal form (2NF) only if it is in 1NF and all nonkey fields are dependant entirely on the candidate key, not just part of it.

I bet the guy who wrote *that* is a lot of fun at parties...

Once all your tables are in the first normal form, the next step is to deal with all the potential redundancy issues. These mainly occur because data is entered more than one time. To fix this, you need to (you guessed it) build new tables. The agent table could be further improved by moving all data about operations to another table. Figure 11.1 shows a special diagram called an Entity Relationship diagram, which illustrates the relationships between these tables.

![](bbox=[0.12, 0.39, 0.73, 0.74])

**FIGURE 11.1**
A basic Entity Relationship Diagram for the spy data.

An Entity Relationship diagram (ER diagram) reveals the relationships between data elements. In this situation, I thought carefully about the data in the spy database. As I thought about the data, three distinct entities emerged. By separating the operation data from the agent data, I have removed redundancy: The user enters operational data only one time. This eliminates several of the problems in the original database. It also fixes the situation where an operation's data was lost because a spy turned out to be a double agent. (I'm still bitter about that defection.)