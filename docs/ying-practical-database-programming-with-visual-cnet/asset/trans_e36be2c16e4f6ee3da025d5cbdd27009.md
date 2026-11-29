

应用程序不受物理表示和访问技术变化的影响。

采用集成数据库方法的主要缺点在于相关的高昂成本。硬件、软件和维护费用都很昂贵。提供安全性、并发性、完整性和恢复功能可能会进一步增加这些成本。此外，由于DBMS由一组复杂的程序组成，需要经过培训的人员来维护它。

## 2.2 开发数据库

数据库开发过程可以遵循经典的系统开发生命周期。

- 1. 问题识别 采访用户，识别用户需求。对用户需求进行初步分析。
- 2. 项目规划 识别解决问题的替代方法。该项目是否需要数据库？如果是，定义问题。确定项目范围。
- 3. 问题分析 识别问题的规格说明。确认项目的可行性。指定详细需求。
- 4. 逻辑设计 勾勒详细的功能规格。确定屏幕设计、报告布局设计、数据模型等。
- 5. 物理设计 开发物理数据结构。
- 6. 实现 选择DBMS。转换数据以符合DBMS要求。编写程序；执行测试。
- 7. 维护 继续修改程序，直到达到预期结果。

开发数据库的另一种方法是通过分阶段的过程，该过程将包括设计模仿现实世界操作的系统概念模型。它应该是灵活的，并随数据库中信息的变化而变化。此外，它不应依赖于物理实现。该过程遵循以下阶段：

- 1. 规划与分析 此阶段大致相当于上述系统开发生命周期中的前三个步骤。这包括需求规格说明、评估替代方案以及确定要生成的输入、输出和报告。
- 2. 概念设计 选择数据模型，并基于规划与分析阶段制定的需求规格开发概念模式。这种概念设计关注数据将如何组织，而无需担心表、键和属性的具体细节。识别将在数据库中表示表的实体；识别将在表中表示字段的属性；并识别每个实体属性关系。实体关系图提供了概念设计的良好表示。
- 3. 逻辑设计 通过创建数据库在实际创建之前将呈现的样子的路线图，将概念设计转换为逻辑设计。识别数据模型；通常是关系模型。定义表（实体）和字段（属性）。为每个表识别主键和外键。定义表之间的关系。
- 4. 物理设计 开发物理数据结构；指定文件组织和数据存储。考虑包括硬件和软件在内的各种资源的可用性。此阶段与实现阶段重叠。它涉及在考虑所用DBMS限制的情况下对数据库进行编程。
- 5. 实现 选择能够满足用户需求的DBMS。实现物理设计。执行测试。如有必要或直到数据库运行满意，进行修改。

## 2.3 示例数据库

我们将使用CSE_DEPT数据库来说明一些基本的数据库概念。表2.1至2.5显示存储在此数据库中的示例数据表。

CSE_DEPT数据库中的数据存储在五个表中——Login、Faculty、Course、Student和StudentCourse。一个表由行和列组成（图2.1）。一行表示一条记录，一列表示一个字段。一行称为元组，一列称为属性。例如，Student表有七列或字段——student_id、name、gpa、credits、major、schoolYear和email。它有五条记录或行。

| user_name | pass_word | faculty_id | student_id |
|---|---|---|---|
| abrown | america | B66750 | |
| ajade | tryagain | | A97850 |
| awoods | smart | | A78835 |
| banderson | birthday | A52990 | |
| bvalley | see | | B92996 |
| dangles | tomorrow | A77587 | |
| hsmith | try | | H10210 |
| jerica | excellent | | J77896 |
| jhenry | fest | H99118 | |
| jking | goodman | K69580 | |
| shballa | india | B86590 | |
| johnson | jeremy | J33486 | |
| ybal | irback | B78880 | |

| faculty_id | faculty_name | office | phone | college | title | email |
|---|---|---|---|---|---|---|
| A52990 | Black Anderson | MTC-218 | 750-378-9987 | Virginia Tech | Professor | banderson@college.edu |
| A77587 | Debby Angles | MTC-320 | 750-330-2276 | University of Chicago | Associate Professor | dangles@college.edu |
| B66750 | Alice Brown | MTC-257 | 750-330-6650 | University of Florida | Assistant Professor | abrown@college.edu |
| B78880 | Ying Bai | MTC-211 | 750-378-1148 | Florida Atlantic University | Assistant Professor | ybai@college.edu |
| B86590 | Sathi Bhalla | MTC-214 | 750-378-1061 | University of Notre Dame | Associate Professor | sbhalla@college.edu |
| H99118 | Jeff Henry | MTC-336 | 750-330-8650 | Ohio State University | Associate Professor | jhenry@college.edu |
| J33486 | Steve Johnson | MTC-118 | 750-330-1116 | Harvard University | Distinguished Professor | sjohnson@college.edu |
| K69580 | Jenny King | MTC-324 | 750-378-1230 | East Florida University | Professor | jking@college.edu |

| course_id | course | credit | classroom | schedule | enrollment | faculty_id |
|---|---|---|---|---|---|---|
| CSC-131A | Computers in Society | 3 | TC-109 | M·W·F: 9:00-9:55 AM | 28 | A52990 |
| CSC-131B | Computers in Society | 3 | TC-114 | M·W·F: 9:00-9:55 AM | 20 | B66750 |
| CSC-131C | Computers in Society | 3 | TC-109 | T·H: 11:00-12:25 PM | 25 | A52990 |
| CSC-131D | Computers in Society | 3 | TC-109 | M·W·F: 9:00-9:55 AM | 30 | B86590 |
| CSC-131E | Computers in Society | 3 | TC-301 | M·W·F: 1:00-1:55 PM | 25 | B66750 |
| CSC-131I | Computers in Society | 3 | TC-109 | T·H: 1:00-2:25 PM | 32 | A52990 |
| CSC-132A | Introduction to Programming | 3 | TC-303 | M·W·F: 9:00-9:55 AM | 21 | J33486 |
| CSC-132B | Introduction to Programming | 3 | TC-302 | T·H: 1:00-2:25 PM | 21 | B78880 |
| CSC-230 | Algorithms & Structures | 3 | TC-301 | M·W·F: 1:00-1:55 PM | 20 | A77587 |
| CSC-232A | Programming I | 3 | TC-305 | T·H: 11:00-12:25 PM | 28 | B66750 |
| CSC-232B | Programming I | 3 | TC-303 | T·H: 11:00-12:25 PM | 17 | A77587 |
| CSC-233A | Introduction to Algorithms | 3 | TC-302 | M·W·F: 9:00-9:55 AM | 18 | H99118 |
| CSC-233B | Introduction to Algorithms | 3 | TC-302 | M·W·F: 11:00-11:55 AM | 19 | H99880 |
| CSC-234A | Data Structure & Algorithms | 3 | TC-302 | M·W·F: 9:00-9:55 AM | 25 | B78880 |
| CSC-234B | Data Structure & Algorithms | 3 | TC-114 | T·H: 11:00-12:25 PM | 15 | J33486 |
| CSC-242 | Programming II | 3 | TC-303 | T·H: 1:00-2:25 PM | 18 | A52990 |
| CSC-320 | Object Oriented Programming | 3 | TC-301 | T·H: 1:00-2:25 PM | 22 | B66750 |
| CSC-331 | Applications Programming | 3 | TC-109 | T·H: 11:00-12:25 PM | 28 | H99118 |
| CSC-333A | Computer Arch & Algorithms | 3 | TC-301 | M·W·F: 10:00-10:55 AM | 22 | A77587 |
| CSC-333B | Computer Arch & Algorithms | 3 | TC-302 | T·H: 11:00-12:25 PM | 15 | A77587 |
| CSC-335 | Internet Programming | 3 | TC-303 | M·W·F: 1:00-1:55 PM | 25 | B66750 |
| CSC-432 | Discrete Algorithms | 3 | TC-206 | T·H: 11:00-12:25 PM | 20 | B86590 |
| CSC-439 | Database Systems | 3 | TC-206 | M·W·F: 1:00-1:55 PM | 18 | B86590 |
| CSE-138A | Introduction to CSE | 3 | TC-301 | T·H: 1:00-2:25 PM | 15 | A52990 |
| CSE-138B | Introduction to CSE | 3 | TC-109 | T·H: 1:00-2:25 PM | 35 | J33486 |
| CSE-330 | Digital Logic Circuits | 3 | TC-305 | M·W·F: 9:00-9:55 AM | 26 | H98880 |
| CSE-332 | Foundations of Semiconductors | 3 | TC-305 | T·H: 1:00-2:25 PM | 24 | K98880 |
| CSE-334 | Elec. Measurement & Design | 3 | TC-212 | T·H: 11:00-12:25 PM | 25 | H99118 |
| CSE-430 | Bioinformatics in Computer | 3 | TC-206 | Thur: 9:30-11:00 AM | 16 | B86590 |
| CSE-432 | Analog Circuits Design | 3 | TC-309 | M·W·F: 2:00-2:55 PM | 18 | H98880 |
| CSE-433 | Digital Signal Processing | 3 | TC-206 | T·H: 2:00-3:25 PM | 18 | K99118 |
| CSE-434 | Advanced Electronics Systems | 3 | TC-213 | M·W·F: 1:00-1:55 PM | 26 | B78880 |
| CSE-436 | Automatic Control and Design | 3 | TC-305 | M·W·F: 10:00-10:55 AM | 29 | J33486 |
| CSE-437 | Operating Systems | 3 | TC-303 | T·H: 1:00-2:25 PM | 17 | A77587 |
| CSE-438 | Advanced Logic & Microprocessor | 3 | TC-213 | M·W·F: 11:00-11:55 AM | 35 | B78880 |
| CSE-439 | Special Topics in CSE | 3 | TC-206 | M·W·F: 10:00-10:55 AM | 22 | J33486 |

| student_id | student_name | gpa | credits | major | schoolYear | email |
|---|---|---|---|---|---|---|
| A78835 | Andrew Woods | 3.26 | 108 | Computer Science | Senior | awoods@college.edu |
| A97850 | Ashley Jade | 3.57 | 116 | Information System Engineering | Junior | ajade@college.edu |
| B92996 | Blue Valley | 3.52 | 102 | Computer Science | Senior | bvalley@college.edu |
| H10210 | Holes Smith | 3.87 | 78 | Computer Engineering | Sophomore | hsmith@college.edu |
| J77896 | Erica Johnson | 3.95 | 127 | Computer Science | Senior | ejohnson@college.edu |

