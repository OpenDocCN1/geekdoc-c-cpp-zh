# # Nested queries that return sets of rows

To illustrate how a nested query returns a set of rows, imagine that you work for a systems integrator of computer equipment. Your company, Zetec Corporation, assembles systems from components that you buy, and then it sells them to companies and government agencies. You keep track of your business with a relational database. The database consists of many tables, but right now you're concerned with only three of them: the PRODUCT table, the COMP_USED table, and the COMPONENT table. The PRODUCT table (shown in Table 12-1) contains a list of all your standard products. The COMPONENT table (shown in Table 12-2) lists components that go into your products, and the COMP_USED table (shown in Table 12-3) tracks which components go into each product.

| Column | Type | Constraints |
| :--- | :--- | :--- |
| Model | CHAR (6) | PRIMARY KEY |
| ProdName | CHAR (35) | |
| ProdDesc | CHAR (31) | |
| ListPrice | NUMERIC (9,2) | |

| Column | Type | Constraints |
| :--- | :--- | :--- |
| CompID | CHAR (6) | PRIMARY KEY |
| CompType | CHAR (10) | |
| CompDesc | CHAR (31) | |

| Column | Type | Constraints |
| :--- | :--- | :--- |
| Model | CHAR (6) | FOREIGN KEY (for PRODUCT) |
| CompID | CHAR (6) | FOREIGN KEY (for COMPONENT) |

A component may be used in multiple products, and a product can contain multiple components (a many-to-many relationship). This situation can cause integrity problems. To circumvent the problems, create the linking table