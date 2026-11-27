# Table 20.3 Test Cases Derived from a Finite State Machine

| State | TC1 | TC2 | TC3 | TC4 | TC5 | TC6 | TC7 | TC8 | TC9 |
|---|---|---|---|---|---|---|---|---|---|
| Idle | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1,3 |
| Missing country and dollar message | | | | | | | | 2 | 2 |
| Country selected | | 2 | 2, 4 | | | 2 | | | 4, 6 |
| U.S. dollar amount entered | | | | 2 | 2, 4 | | 2 | | |
| Missing U.S. dollar msg | | | 3 | | | | | | 5 |
| Both inputs done | | 3 | 5 | 3 | 5 | 3 | 3 | | 7 |
| Missing country msg | | | | | 3 | | | | |
| Equivalent amount displayed | | 4 | 6 | 4 | 6 | | | | |
| Idle | 2 | 5 | 7 | 5 | 7 | 1 | 1 | 1 | 1 |

# References

Larman, Craig, Applying UML and Patterns: An Introduction to Object-Oriented Analysis and Design, Prentice-Hall, Upper Saddle River, NJ, 1998.

Zak, Diane, Programming with Microsoft Visual Basic 6.0-Enhanced Edition, Course Technology, Inc., 2001.