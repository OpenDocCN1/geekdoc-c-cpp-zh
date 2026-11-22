

允许一个第四个参数，用于保存可能的测试分数。如果未向构造函数传递可能分数的值，则可能分数值默认为 100。（如果为可能分数传递 0 值，则强制可能分数为 1，以便在计算成绩时不除以 0。）构造函数计算学生的百分比（用分数除以可能分数），并根据以下标准分配字母等级：90% 及以上 (A)，80% (B)，70% (C)，以及 60% (D)。创建一个 main() 函数，实例化并显示足够多的 StudentGrade 对象以测试各种分数和可能分数值。将文件保存为 StudentGrade.cpp.

- 8. 创建一个名为 Car 的类。Car 类包含一个名为 count 的静态整数字段。创建一个构造函数，每次创建 Car 时将 1 加到 count 并显示 count。创建一个析构函数，每次 Car 超出作用域时将 1 从 count 中减去并显示 count。编写一个 main() 函数，声明一个包含五个 Car 对象的数组。输出包含五个构造函数消息和五个析构函数消息，每条消息都显示当前计数，类似于图 8-34 中的输出。将文件保存为 Car.cpp.

![](img/931ae0131a3043a96531f0f62c6ccd8c_403_0.png)

图 8-34 Car 程序的输出

- 9. 创建一个名为 MagazineSubscription 的类。包含订阅者字段（使用在练习 3 中创建的 Person 类）以及订阅的开始日期和到期日期（使用在练习 2 中创建的 Date 类）。包含一个接受三个参数的构造函数——一个 Person 和两个 Date。还包含一个显示函数，该函数通过调用 Person 和 Date 的显示函数来显示 MagazineSubscription 字段。编写一个 main() 函数，在其中实例化一个 Person 对象和两个 Date 对象。将这些作为参数传递给用于实例化 MagazineSubscription 对象的构造函数。显示 MagazineSubscription 对象。将文件保存为 MagazineSubscription.cpp.

- 10. 创建一个名为 DentalAppointment 的类。包含患者数据字段（使用练习 3 中的 Person 类）、日期（使用练习 2 中的 Date 类）、时间（使用练习 4 中的 Time 类）以及预约时长（分钟）。还包含一个包含预约结束时间的字段；该字段将基于开始时间和时长，使用 Time 类中向 Time 对象添加分钟数的函数进行计算。DentalAppointment 构造函数需要名、姓，以及预约的月、日、年、时和分。允许带有或不带有额外预约时长参数来构造 DentalAppointment，当未提供参数时，强制时长为 30 分钟。构造函数不允许任何超过 240 分钟的预约。构造函数基于开始时间和时长计算预约结束时间。还为 DentalAppointment 类包含一个显示函数。编写一个 main() 函数，循环至少三次，提示用户输入 DentalAppointment 数据并显示所有这些信息。（注意，如果使用 Person 类的显示函数，邮政编码将为“X”；这是可以接受的。）图 8-35 显示了输入典型患者后的输出。将文件保存为 DentalAppointment.cpp.

![](img/931ae0131a3043a96531f0f62c6ccd8c_404_0.png)

图 8-35 DentalAppointment 的典型执行

- 11. 创建一个名为 IceCreamCone 的类，包含口味、球数、蛋筒类型和价格字段。除非提供参数，否则口味默认为“Vanilla”，球数默认为 1，蛋筒类型默认为“Sugar”。构造函数根据每球 75 美分计算价格，华夫饼蛋筒额外加收 40 美分。编写一个 main() 函数来演示该类工作正确。将文件保存为 IceCreamCone.cpp.

- 12. 创建一个名为 Instructor 的类。它包含名、姓和办公室号码，其唯一构造函数要求这三项均作为参数。创建一个名为 Classroom 的类。它包含建筑物和房间号码，其唯一构造函数要求这两项均作为参数。创建一个名为 CollegeCourse 的类。CollegeCourse 包含一个 Instructor、一个 Classroom 和学分数量。其构造函数要求教师的名和姓、教师的办公室号码、Classroom 的建筑物和房间号码，以及学分数量。这些类中的每一个都包含一个显示对象值的函数。编写一个 main() 函数，实例化至少两个 CollegeCourse 对象并显示它们的值。将文件保存为 CollegeCourse.cpp.

- 13. 创建一个名为 PlayingCard 的类。它包含四个字段——标准扑克牌的数值和花色，均采用数值和字符串格式（例如，12 可能是“Queen”）。每个 PlayingCard 在构造时即分配其值。创建另一个名为 Hand 的类，它代表一副标准扑克牌，由五个 PlayingCard 组成。Hand 构造函数应随机为其五个 PlayingCard 分配值，且不得有重复。换句话说，Hand 中可以有多个 4 和多个红桃，但只能有一个红桃 4。编写一个 main() 函数，声明一个 Hand 并显示其值。将文件保存为 FiveUniqueCards.cpp.

- 14. 随书提供的数据文件中 Chapter08 文件夹下的以下每个文件都包含语法和/或逻辑错误。确定每个文件中的问题并修复程序。通过在文件名中添加“Fixed”来保存解决方案，例如 DEBUG8-1Fixed.cpp.
  - a. DEBUG8-1.cpp
  - b. DEBUG8-2.cpp
  - c. DEBUG8-3.cpp
  - d. DEBUG8-4.cpp

## 案例项目 1

- a. 你一直在为 Teacher’s Pet Software 开发一个 Fraction 类，该类包含多个字段和函数。
  向该类添加两个构造函数。第一个接受两个整数值，分别表示分子和分母。如果向构造函数传递一个整数，则将其用作分子，并为分母使用默认值 1。如果未向构造函数传递任何值，则为分子使用默认值 0，为分母使用默认值 1。当任何 Fraction 以 0 作为分母参数构造时，强制分母值为 1。
  第二个构造函数需要三个参数：Fraction 的整数部分、分子和分母。当使用三个整数参数实例化任何 Fraction 对象时，此构造函数将执行。与其他构造函数一样，当任何 Fraction 以 0 作为分母参数构造时，强制分母值为 1。
  每次构造 Fraction 对象时，自动将 Fraction 缩减为正确格式。例如，使用 0、2 和 4 作为参数创建的 Fraction 应缩减为 1/2，而作为 3 10/2 创建的 Fraction 应缩减为 8 0/1。
  编写一个 main() 函数，声明多个 Fraction 对象，并确认该类工作正确。
  将文件保存为 Fraction.cpp.

- b. 创建一个 MathProblem 类，包含四个 Fraction 对象：问题中的第一个 Fraction 操作数、问题中的第二个 Fraction 操作数、用户对问题的 Fraction 答案以及问题的正确 Fraction 答案。MathProblem 类还包含一个字符字段，用于存储运算符（目前假设运算符将是 + 或 *），并包含一个名为 isAnswerCorrect 的整数或布尔字段，指示用户是否正确回答了问题。例如，一个包含 1/2、1/4 和 + 作为操作数和运算符、3/4 作为正确答案、3/8 作为用户答案的 MathProblem 对象，其 isAnswerCorrect 字段将包含 0 或 false，因为正确答案和用户答案不匹配。如果用户答案等价于正确答案，则将 isAnswerCorrect 字段设置为 true；例如，如果 3/4 是正确答案，那么 3/4、6/8 和 9/12 都是正确的。
  包含一个名为 setProblem() 的函数，该函数使用包含两个 Fraction 操作数和一个运算的参数来设置 MathProblem 的值。该函数计算并存储正确答案，将 0 分配给用户答案，并将 isAnswerCorrect 设置为 0 或 false。包含一个 displayProblem() 函数，该函数将数学问题显示为问题，以及一个 askUserForAnswer() 函数，该函数从键盘接受用户答案并为 isAnswerCorrect 分配适当的值。
  包含您认为有用且适当的任何其他 MathProblem 函数。编写一个 main() 函数，声明五个可用于测试学生分数运算技能的 MathProblem 对象。为 MathProblems 分配值。显示问题并接受答案。完成五个问题后，显示每个问题，以及学生的答案、正确答案和指示学生是否正确的消息。最后，向学生显示一个分数，指示回答正确的问题百分比。将文件保存为 MathProblem.cpp.

## 案例项目 2

- a. 你一直在为 Parkville Bank 开发一个 BankAccount 类，该类包含多个字段和函数。在前面的章节中，你将利率声明为静态和常量；删除这些修饰符以及将利率定义为 0.03 的定义。向该类添加一个构造函数，该构造函数接受账号、余额和利率的参数。账号是必需的，但如果未向构造函数提供参数，余额和利率均默认为 0。如果账号不在 1000 到 9999 之间（包含），则强制将其设为零。如有必要，修改显示函数，以便显示所有 BankAccount 字段。编写一个 main() 函数，声明多个 BankAccount 对象并确认该类工作正确。将文件保存为 BankAccount.cpp.

- b. Parkville Investment Consulting 跟踪客户的资产组合。创建一个名为 Portfolio 的类，包含客户编号和两个 BankAccount 对象——一个用于支票账户，一个用于储蓄账户。包含另外两个 double 字段，用于股票市场持有总值和房地产持有总值。Portfolio 构造函数要求支票账户数据（账号和余额）、储蓄账户数据（账号、余额和利率）以及股票市场和房地产持有的价值。构造函数调用一个名为 balancePortfolio() 的函数，该函数确定相对百分比的 the

