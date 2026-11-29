Another way of stating this is that in order to achieve 3NF no column should depend upon any monkey column. If column B depends on column A, then A is said to functionally determine column B; hence the term determinant. Another definition of 3NF says that the table should be in 2NF and only terms it contains are candidate keys.

In the customer table in Figure 2.8, all nonkey columns depend on the primary key—the course id. In addition, name and phone columns also depend on faculty_id. This table is in second normal form, but it suffers from update, addition, and deletion anomalies because of transitive dependencies. In order to conform to third normal form we can split this table into two tables, Course and Instructor (Tables 2.11 and 2.12). Now we have eliminated the transitive dependencies that are apparent in the Course table in Table 2.10.

# Table 2.10 The Old Course Table

| course_id | course | classroom | faculty_id | faculty_name | phone |
|---|---|---|---|---|---|
| CSC-131A | Computers in Society | TC-109 | A52990 | Black Anderson | 750-378-9987 |
| CSC-131B | Computers in Society | TC-114 | 866750 | Alice Brown | 750-330-6650 |
| CSC-131C | Computers in Society | TC-109 | A52990 | Black Anderson | 750-378-9987 |
| CSC-131D | Computers in Society | TC-109 | 886590 | Satish Bhalla | 750-378-1061 |
| CSC-131E | Computers in Society | TC-301 | B66750 | Alice Brown | 750-330-6650 |
| CSC-1311 | Computers in Society | TC-109 | A52990 | Black Anderson | 750-378-9987 |
| CSC-132A | Introduction to Programming | TC-303 | J33486 | Steve Johnson | 750-330-1116 |
| CSC-132B | Introduction to Programming | TC-302 | B78880 | Ying Bai | 750-378-1148 |

# Table 2.11 The New Course Table

| course_id | course | classroom |
|---|---|---|
| CSC-131A | Computers in Society | TC-109 |
| CSC-131B | Computers in Society | TC-114 |
| CSC-131C | Computers in Society | TC-109 |
| CSC-131D | Computers in Society | TC-109 |
| CSC-131E | Computers in Society | TC-301 |
| CSC-1311 | Computers in Society | TC-109 |
| CSC-131A | Computers in Society | TC-109 |
| CSC-132A | Introduction to Programming | TC-303 |
| CSC-132B | Introduction to Programming | TC-302 |

# Table 2.12 The New Instructor Table

| faculty_id | faculty_name | phone |
|---|---|---|
| A52990 | Black Anderson | 750-378-9987 |
| B66750 | Alice Brown | 750-330-6650 |
| A52990 | Black Anderson | 750-378-9987 |
| B66590 | Satish Bhalla | 750-378-1061 |
| B66750 | Alice Brown | 750-330-6650 |
| A52990 | Black Anderson | 750-378-9987 |
| J33486 | Steve Johnson | 750-330-1116 |
| B78880 | Ying Bai | 750-378-1148 |
| A77587 | Debby Angles | 750-330-2276 |