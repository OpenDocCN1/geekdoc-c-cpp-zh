

```scala
var i = j - 1
val tmp = a(j)
while (i > 0 && a(i).factor > tmp.factor) {
  a(i + 1) = a(i)
  i -= 1
}
a(i + 1) = tmp
}

def rankEmployees(data:List[DayData]):Array[OperatorEfficiencyFactor] = {
  val rides = data.map(_.ride).distinct
  val averages = for(ride <- rides) yield {
    val days = data.filter(_.ride==ride)
    RideAverage(ride, days.map(_.numRiders).sum.toDouble/days.length)
  }
  val dataByOperator = for(day <- data; op <- day.operators) yield {
    OperatorDailyData(op, day.ride, day.numRiders)
  }
  val operators = dataByOperator.map(_.name).distinct
  val opRideAverages = for(op <- operators) yield {
    val opDays = dataByOperator.filter(_.name == op)
    val rideAvs = for(ride <- rides; if opDays.exists(_.ride==ride)) yield {
      val opRides = opDays.filter(_.ride == ride)
      RideAverage(ride, opRides.map(_.numRiders).sum.toDouble/opRides.length)
    }
    OperatorRideAverages(op, rideAvs)
  }
  val operatorFactors = (for(OperatorRideAverages(op, rideAvs) <- opRideAverages)
    yield {
      val factors = for(RideAverage(ride,av) <- rideAvs) yield {
        av/averages.filter(_.ride==ride).head.avNum
      }
      OperatorEfficiencyFactor(op,factors.sum/factors.length)
    }).toArray
  insertionSortByEfficiency(operatorFactors)
  operatorFactors
}

def rideInput(ri:RideData):Array[String] = {
  println(ri.name)
  println(employeeInfo.filter(_.rides.contains(ri.name)).map(_.name)
    .zipWithIndex.mkString(" "))
  readLine().split(" +")
}

def inputDay:List[DayData] = {
  println("What day of the week is this for?")
  val dow = readLine()
  println("For each ride displayed, enter the number of riders for the day followed
by employee numbers from this list with spaces in between.")
  for(ri <- rideInput;
    val input = rideInput(ri)
    if input.head.toInt>0) yield {
    DayData(ri.name, dow, input.tail.map(_.toInt).map(employeeInfo).map(_.name),
    input.head.toInt)
  }
}

def inputRideDayData {
  println("What month/year do you want to enter data for?")
  readLine().trim.split("/") match {
  case Array(monthText, yearText) =>
    val (month, year) = (monthText.toInt, yearText.toInt)
    if(years.exists(_.year==year)) {
    years = for(y <- years) yield {
      if(y.year==year) {
      y.copy(months = {
        if(y.months.exists(_.month==month)) {
        for(m <- y.months) yield {
          if(m.month==month) {
          m.copy(days = inputDay :: m.days)
          } else m
        }
        } else MonthData(month, inputDay) :: y.months
      })
      } else y
    }
    } else {
    years ::= YearData(year,MonthData(month, inputDay)::Nil)
    }
  case _ =>
    println("Improper format. Needs to be numeric month followed by numeric year
with a / between them.")
  }
}

def hireEmployee {
  println("What is the new employees name?")
  val name = readLine()
  employeeInfo ::= EmployeeData(name,Nil)
}

def trainEmployee {
  println("Which employee is training for a new ride?")
  println(employeeInfo.map(_.name).zipWithIndex.mkString(" "))
  val empNum = readInt()
  employeeInfo = for ((e,i) <- employeeInfo.zipWithIndex) yield {
  if(i==empNum) {
    val avail = rideInfo.map(_.name).diff(e.rides)
    println("Which rides should be added? (Enter space separated numbers.)")
    println(avail.zipWithIndex.mkString(" "))
    e.copy(rides = (readLine().split(" +").map(_.toInt).map(avail).toList ::: e.rides)
  } else e
  })
}

def addRide {
  println("What is the name of the new ride?")
  val name = readLine()
  println("How many operators does it need?")
  val ops = readInt()
  println("At what rider count should another operator be added?")
  val heavy = readInt()
  rideInfo ::= RideData(name, ops, heavy)
}

var input = 0
do {
  println("""What would you like to do?
1) Add ridership for a day.
2) Add an Employee.
3) Add training to an employee.
4) Add a ride.
5) Get schedule options for a week.
6) Rank Employees
7) Quit.""")
  input = readInt()
  input match {
  case 1 => inputRideDayData
  case 2 => hireEmployee
  case 3 => trainEmployee
  case 4 => addRide
  case 5 => buildWeeklySchedules
  case 6 =>
    println("What month or year do you want to rank for?")
    println(readLine().trim.split(""""/""") match {
    case Array(monthText, yearText) =>
      val year = yearText.toInt
      val month = monthText.toInt
      val y = years.filter(_.year==year)
      if(y.isEmpty) "Year not found."
      else {
      val m = y.head.months.filter(_.month==month)
      if(m.isEmpty) "Month not found."
      else {
        rankEmployees(m.head.days).mkString("\n")
      }
      }
    case Array(yearText) =>
      val year = yearText.toInt
      val y = years.filter(_.year==year)
      if(y.isEmpty) "Year not found."
      else {
      rankEmployees(y.head.months.flatMap(_.days)).mkString("\n")
      }
    case _ => "Invalid input"
    })
  case _ =>
  }
} while(input!=7)
XML.save(args(0), <themeParkData>
  {years.map(yearToXML)}
  {rideInfo.map(rideDataToXML)}
  {employeeInfo.map(employeeToXML)}
</themeParkData>)
```

底部有全新的代码，用于允许将数据输入添加到主变量中。还有一个 do-while 循环来处理菜单功能。脚本最后将主数据元素保存回同一个 XML 文件。

## 14.4 章末材料

### 14.4.1 概念总结

- XML 是一种文本标记语言，可用于对任意数据进行编码。作为文本，它与纯文本文件一样易于处理，但它允许你为文件中的值附加含义，且解析的灵活性使得扩展 XML 文件比纯文本文件更容易。
- XML 文件由标记和内容组成。内容是纯文本。标记有多种选项，必须遵循一定的格式。
  - 主要的标记是标签。标签以 `<` 开头，以 `>` 结尾。每个标签都有一个名称。
  - 匹配的开始标签和结束标签的组合定义了一个元素。元素可以包含内容和其他元素。
  - 开始标签可以附加属性以存储基本信息。
  - 无法作为纯文本出现的特殊字符可以通过以 `&` 开头、以 `;` 结尾的标记符来指定。
  - 你可以通过以 `<!--` 开头、以 `-->` 结尾将注释放入 XML 文件中。
  - XML 文件的全部内容必须包含在单个元素内。
- Scala 语言对 XML 提供原生支持。这使得在 Scala 中处理 XML 比在大多数其他语言中容易得多。XML 元素可以直接写入 Scala 源代码中。
  - 可以使用 `XML.loadFile(fileName:String):Elem` 加载 XML 文件。
  - 可以使用 `\` 和 `\\` 运算符从 XML 中提取内容。
  - 你可以通过键入 XML 字面量来构建 XML。你可以通过将 Scala 代码包围在花括号中来将其放入 XML。
  - 可以使用 `XML.save(fileName:String,node:Node)` 将 XML 写回文件。
  - 可以使用 XML 创建模式，但属性不能作为匹配的一部分。可以通过在花括号中包含名称来绑定值。

### 14.4.2 自主学习

将以下语句输入 REPL 并查看它们的作用。有些会产生错误。你应该尝试弄清楚原因。尝试一些变体，以确保你理解正在发生的事情。

```scala
scala> val ml1 = <tag>contents</tag>
scala> xml1.text
scala> val <tag>(str)</tag> = ml1
scala> val ml2 = <data type="simple">
 | <language>Scala</language>
 | <Lesson>Programming is an art.</Lesson>
 | </data>
scala> <data>
scala> ml2 \ "Language"
scala> ml2 \ "lesson"
scala> val xml3 = <randPoints>
 | {(1 to 20).map(i => <point x={math.random.toString}
 | y={math.random.toString}/>)}
 | </randPoints>
scala> (xml3 \ "point").map(p => {
 | val x = (p \ "@x").text.toDouble
 | val y = (p \ "@y").text.toDouble
 | math.sqrt(x*x+y*y)
 | })
scala> for(<point x={x} y={y}/> <- xml3) yield math.sqrt(x*x+y*y)
scala> val xml4 = <randPoints>
 | {(1 to 20).map(i => <point><x>{math.random}</x><y>{math.random}</y></point>)}
 | </randPoints>
scala> for(<point><x>{x}</x><y>{y}</y></point> <- xml4 \ "point") println(x+ " " +y)
```

### 14.4.3 练习

1. 第 10 章有几个练习，要求你为多种不同类型的数据设计样例类。对于每个练习，编写代码以实现与 XML 之间的转换。
   - 学生成绩单。
   - 房屋零售商信息。
   - 运动队数据。
2. 在本书的网站上有许多 XML 数据文件。编写样例类来表示每个文件中的数据，然后编写代码加载文件并从中构建对象。
3. 选择你编写的其他一些样例类，创建代码将其与 XML 之间进行转换。
4. 为你访问的某个网站找到一个 Really Simple Syndication（RSS）源，并将源保存为文件。使用 Scala 浏览 XML。

