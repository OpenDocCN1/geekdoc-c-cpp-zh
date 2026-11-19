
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

There is completely new code at the bottom to allow for data entry that is added to the main variables. There is also a do-while loop that handles the menu functionality. The script ends by saving the main data elements back out to the same XML file.

## 14.4 End of Chapter Material

### 14.4.1 Summary of Concepts

- XML is a text markup language that can be used to encode arbitrary data. Being text means that it is as easy to work with as flat text files, but it allow you to attach meaning to the values in the file and the flexibility of the parsing makes it easier to extend XML files than flat text files.
- An XML file is composed of markup and content. The content is plain text. Markup has a number of options as must follow a certain format.
  - The primary markup is tags. A tag starts with < and ends with >. Each tag has a name.
  - The combination of a matching start and end tag defines an element. An element can contain content and other elements.
  - Start tags can be given attributes to store basic information.
  - Special characters that can not appear as plain text can be specified by markup tokens that begin with a & and end with a ;.
  - You can put comments into an XML file by starting them with <!-- and ending them with -->.
  - The entire contents of an XML file must be held inside of a single element.
- The Scala language has native support for XML. This makes it significantly easier to work with XML in Scala than in most other languages. XML elements can be written directly into Scala source code.
  - An XML file can be loaded using XML.loadFile(fileName:String):Elem.
  - The \ and \\ operators can be used to pull things out of XML.
  - You can build XML by typing in XML literals. You can put Scala code into the XML by surrounding it with curly braces.
  - XML can be written back out to file using XML.save(fileName:String,node:Node).
  - Patterns can be made using XML with the limitation that attributes can not be part of the match. values can be bound by including names in curly braces.

### 14.4.2 Self-Directed Study

Enter the following statements into the REPL and see what they do. Some will produce errors. You should try to figure out why. Try some variations to make sure you understand what is going on.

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

### 14.4.3 Exercises

1. Chapter 10 had several exercises where you were supposed to design case classes for a number of different types of data. For each of those, write code to convert to and from XML.
   - A transcript for a student.
   - Retailor information for a house.
   - Data for a sports team.
2. On the website for the book there are a number of XML data files. Write case classes to represent that data in each one and then write code to load the files and build objects from it.
3. Pick some other case class that you have written and create code to convert it to and from XML.
4. Find a Really Simple Syndication (RSS) feed for a website you visit and save the feed as a file. Use Scala to look through the XML.
