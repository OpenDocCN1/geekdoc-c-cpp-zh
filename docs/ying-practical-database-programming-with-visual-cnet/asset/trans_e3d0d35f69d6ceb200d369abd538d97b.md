

## 表 2.5 学生课程表

| s_course_id | student_id | course_id | credit | major |
|---|---|---|---|---|
| 1000 | 010210 | CSC-1310 | 3 | CE |
| 1001 | 892996 | CSC-132A | 3 | CS/IS |
| 1002 | 177896 | CSC-335 | 3 | CS/IS |
| 1003 | 478835 | CSC-331 | 3 | CE |
| 1004 | 010210 | CSC-234B | 3 | CE |
| 1005 | 177996 | CSC-234A | 3 | CS/IS |
| 1006 | 892996 | CSC-233A | 3 | CS/IS |
| 1007 | 478835 | CSC-132A | 3 | CE |
| 1008 | 478835 | CSC-432 | 3 | CE |
| 1009 | 478835 | CSE-434 | 3 | CE |
| 1010 | 177896 | CSC-439 | 3 | CS/IS |
| 1011 | 110210 | CSC-132A | 3 | CE |
| 1012 | 110210 | CSC-331 | 2 | CE |
| 1013 | 478835 | CSC-335 | 3 | CE |
| 1014 | 478835 | CSE-438 | 3 | CE |
| 1015 | 177996 | CSC-432 | 3 | CS/IS |
| 1016 | 497850 | CSC-132B | 3 | ISE |
| 1017 | 497850 | CSC-234A | 3 | ISE |
| 1018 | 497850 | CSC-331 | 3 | ISE |
| 1019 | 497850 | CSC-335 | 3 | ISE |
| 1020 | 177996 | CSE-439 | 3 | CS/IS |
| 1021 | 892996 | CSC-230 | 3 | CS/IS |
| 1022 | 478835 | CSE-332 | 3 | CE |
| 1023 | 892996 | CSE-430 | 3 | CE |
| 1024 | 177996 | CSC-333A | 3 | CS/IS |
| 1025 | 110210 | CSE-433 | 3 | CE |
| 1026 | 110210 | CSE-334 | 3 | CE |
| 1027 | 892996 | CSC-131C | 3 | CS/IS |
| 1028 | 892996 | CSC-439 | 3 | CS/IS |

![](img/11be9e4dde15044cb2e8250d8afd8922_44_0.png)

图 2.1 表中的记录和字段。

## 2.3.1 关系数据模型

数据模型就像开发数据库的蓝图。它描述了数据库的结构以及各种数据关系和数据上的约束。这些信息用于构建表、键和定义的关系。关系模型意味着用户将数据库视为由关系组成，关系是表的数据库术语。必须正确表示表中的所有数据元素。为了实现这些目标，设计师使用各种工具。最常用的工具是实体-关系模型（ER）。一个经过周密规划的模型将产生一致的结果，并在以后需要时允许进行更改。下一节将进一步阐述 ER 模型。

## 2.3.2 实体-关系模型 (ER)

ER 模型最初由 Peter Chen 于 1976 年提出和开发。此后，Charles Bachman 和 James Martin 对其进行了一些改进。该模型旨在以概念模式的形式传达数据库设计。ER 模型基于这样的认知：现实世界由实体、它们的属性和关系组成。ER 模型以图形形式表示为实体-关系图（ERD）。ERD 是一种主要的建模工具；它们以图形方式描述数据库的逻辑结构。ER 图可以轻松用于构建关系表，并且是向最终用户或开发人员传达数据库设计的良好载体。ERD 的三个主要组件是实体、关系和属性。

### 实体

实体是一个数据对象，可以是真实的也可以是抽象的，我们希望收集其相关信息。例如，我们可能希望收集关于一个人、一个地点或一件事物的信息。ER 图中的实体将转换为一个表。最好将其称为实体集。一些常见的示例包括部门、课程和学生。实体的单个出现称为实例。CSE_Dept 数据库中有四个实体：Login、Faculty、Course 和 Student。每个实体都将转换为同名的表。Faculty 实体的一个实例将是 Alice Brown 及其属性。

### 关系

数据库由相关实体组成。实体之间存在自然关联，这被称为关系。例如，

- 学生选修课程。
- 部门提供特定课程。
- 员工被分配到部门。

一个实体与相关实体的单个出现相关联的出现次数称为基数。

### 属性

每个实体都有与其关联的属性或值。实体的属性映射到表中的字段。Database Processing 是名为 Courses 的实体的一个属性。属性的域是属性可以获取其值的所有可能值的集合。

## 2.4 标识键

### 2.4.1 主键和实体完整性

能够唯一标识实体的一个且仅一个实例的属性称为主键。有时主键由多个属性组成。这被称为复合键。实体完整性规则规定，主键（复合键）的任何成员属性都不能接受空值。

FacultyID 可用作 Faculty 实体的主键，前提是所有教职员工都已分配了唯一的 FacultyID。但是，在选择属性作为主键时必须谨慎。Last Name 可能不是一个好的主键，因为一个部门可能有多个姓氏相同的人。CSE_DEPT 数据库的主键如表 2.6 所示。

主键在关系数据库中提供元组级寻址机制。一旦将属性定义为实体的主键，DBMS 将强制执行主键的唯一性。为主键字段插入重复值将失败。

### 2.4.2 候选键

可以有多个属性唯一标识实体的一个实例。这些被称为候选键。其中任何一个都可以用作主键。例如，ID Number 和 Social Security Number 都可以用作合适的主键。未用作主键的候选键称为备用键。

### 2.4.3 外键和参照完整性

外键用于在表之间创建关系。它是一个表中的一个属性，其值需要与另一个表中的主键匹配。外

| faculty_id | faculty_name | office | phone | college | title | email |
|---|---|---|---|---|---|---|
| A52990 | Black Anderson | MTC-218 | 750-378-9987 | Virginia Tech | Professor | banderson@college.edu |
| A77587 | Debby Angles | MTC-320 | 750-330-2276 | University of Chicago | Associate Professor | dangles@college.edu |
| B66750 | Alice Brown | MTC-257 | 750-330-6650 | University of Florida | Assistant Professor | abrown@college.edu |
| B78880 | Ying Bai | MTC-211 | 750-378-1148 | Florida Atlantic University | Associate Professor | ybai@college.edu |
| B66590 | Satish Bhalla | MTC-214 | 750-378-1061 | University of Notre Dame | Associate Professor | sbhalla@college.edu |
| H99118 | Jeff Jeny | MTC-326 | 750-330-8650 | Ohio State University | Associate Professor | jjeny@college.edu |
| J33486 | Steve Johnson | MTC-118 | 750-330-1116 | Harvard University | Distinguished Professor | sjohnson@college.edu |
| K69880 | Jorney King | MTC-324 | 750-378-1230 | East Florida University | Professor | jking@college.edu |

键用于强制执行参照完整性，该规则指出，除非在与其逻辑关联的相关表中存在相应记录，否则不得向包含外键的表中添加记录。此外，参照完整性规则还意味着，表中每个外键的值必须与相关表的主键匹配或为空。MS Access 还提供级联更新和级联删除，这意味着一个相关表中的更改将反映在另一个相关表中。

考虑示例数据库 CSE_DEPT 中的 Course 和 Faculty 两个表。Course 表有一个名为 faculty_id 的外键，它是 Faculty 表中的主键。这两个表通过 faculty_id 链接在逻辑上相关。参照完整性规则意味着，我们不能向 Course 表中添加一个 faculty_id 不在 Faculty 表中列出的记录。换句话说，两个相关表之间必须存在逻辑链接。其次，如果我们更改或删除 Faculty 表中的 faculty_id，则必须在 Course 表中反映此更改，这意味着 Course 表中的所有记录都必须使用级联更新或级联删除进行修改（表 2.7）。

## 表 2.7 Course（仅显示部分数据）

| course_id | course | faculty_id |
|---|---|---|
| CSC-132A | Introduction to Programming | J33486 |
| CSC-132B | Introduction to Programming | B78880 |
| CSC-230 | Algorithms & Structures | A77587 |
| CSC-232A | Programming I | B66750 |
| CSC-232B | Programming I | A77587 |
| CSC-233A | Introduction to Algorithms | H99118 |
| CSC-233B | Introduction to Algorithms | K69880 |
| CSC-234A | Data Structure & Algorithms | B78880 |

## Faculty（仅显示部分数据）

| faculty_id | faculty_name | office |
|---|---|---|
| A52990 | Black Anderson | MTC-218 |
| A77587 | Debby Angles | MTC-320 |
| B66750 | Alice Brown | MTC-257 |
| B78880 | Ying Bai | MTC-211 |
| B86590 | Salsih Bhalla | MTC-214 |
| H99118 | Jeff Henry | MTC-336 |
| J33486 | Steve Johnson | MTC-118 |
| K69880 | Jenney King | MTC-324 |

## 2.5 定义关系

### 2.5.1 连接性

连接性是指实体可以具有的关系类型。基本上，它可以是一对一、一对多和多对多。在 ER 图中，通过在关系图的两端之一放置 1、M 或 N 来指示这些关系。图 2.2 说明了此表示法的使用。

- 当实体 A 的一个实例仅与实体 B 的一个实例相关联时，就会发生一对一 (1:1) 关系，例如，LogIn 表中的 user_name 和 Student 表中的 user_name（图 2.2）。
- 当实体 A 的一个实例与实体 B 的零个、一个或多个实例相关联时，就会发生一对多 (1:M) 关系。但是，实体 B 仅与实体 A 的一个实例相关联。例如，一个部门可以有许多教职员工；每个教职员工仅分配到一个部门。在 CSE_DEPT 数据库中，一对多关系由 Faculty 表中的 faculty_id 和

