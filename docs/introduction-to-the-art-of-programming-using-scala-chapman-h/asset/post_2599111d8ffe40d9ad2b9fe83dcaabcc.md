
The ultimate form of coverage, path coverage, is generally unattainable for any program even modest size. Having path coverage implies that you have tested every possible path that the execution could take through the code. Consider a simple function with three `if` statements one after the other. One path through the code would have all three evaluate to `true`. Another path might have the first two `true` and the last `false`. There are actually eight different paths through such a function. If you add another `if`, the number of paths doubles to 16. Path coverage requires exponentially many different cases be tested as conditional statements are added. If that was not bad enough, a single `while` loop creates an infinite number of different paths as the loop could execute zero, one, two, or more times. Each one is a different path through the code. As such, path coverage is generally viewed as an unattainable ideal for anything beyond fairly simple functions.

Due to the challenges of getting good coverage on large collections of code, it is common to do testing on small blocks at a time. This process is called Unit Testing. Each different unit of the code has a test suite written for it that checks its functionality independent of other parts of the code. These test suites are run over and over again during development to make sure that no new changes break code that was written earlier.

The real advantage of Unit Testing is that in a small unit, one can hope to get fairly complete path coverage. However, it is not sufficient to only do Unit tests. As the different units are assembled, they have to be put through integration tests that test how the pieces work together. It is very possible for two units of code to work perfectly in isolation and fail miserably when they are put together.

## Views (Advanced Topic)

The collection methods that we learned about in chapter 7 provide you with the ability to write concise expressions that have remarkable power. Unfortunately, if you string together many of these methods, the result can be inefficient code. Consider the following for some `List` of `Int`s.

```
numList.filter(_>70).map(_/10-6).sum
```

This expression makes two `List`s and runs through `List`s a total of three times. It first runs through `numList` with the `filter` and produces a new `List` of the elements that pass the `filter`. It then runs through that `List` and maps the elements to create another `List`. Finally it runs through that `List` and takes the sum of the elements. The multiple intermediate `List`s and the iteration through them is inefficient.

All of this extra work happens because the `List` type is a `STRICT` TYPE. That means that whatever it contains is truly kept in memory as a real structure. For expressions like this we would like the ability to have a non-strict representation for the `List`. In Scala such things are called **Views**. Most operations on a `View` accrue the operation without actually performing it. Later on, the operations can be forced which will cause them to actually happen and produce a strict representation.

To get a call to the `view` method of a collection. Operations like `map` and `filter` that are done on the `View` will give you a new `View` type that has a memory of what operations are to be performed, but the work will not have been done yet. You can force the operations to be applied to give you back a strict representation of the data with the `force` method. Some other methods, such as `sum`, which produce a final value, will also force the accrued operations to be performed. So the above could be done using `View`s in the following way.

```
numList.view.filter(_ > 0).map(_ / 10).sum
```

This code only runs through the collection once at the call to sum and does not create any intermediate Lists. If numList were particularly long, this could provide a significant benefit.

## 8.6 Putting it Together

Going back to the theme park, imagine that you have the job of scheduling workers to operate rides. Your scheduling needs to take into account a number of different factors. Each ride needs a minimum number of operators and, on days when there are lots of people riding, that number needs to be increased. Also, the people who are working have to be trained to operate rides. Not everyone has been trained for every ride, so you have to make sure you have enough people scheduled who can operate each ride.

You have data from multiple weeks telling you how many people ride each ride on different days of the week. That is fairly consistent so you will use averages of those values to plan for each day. It is possible to write a program that will generate optimal schedules for an entire week. We are not yet at the point where we are ready to write such a program. Instead, we will write a program that outputs potential schedules for each day of the week. This will help you to build schedules, but will not complete the entire task for you.

The script needs to start by reading in all the data on rides and employees. There will need to be a fair bit of this so this is a script that should probably be run using input redirection and having the contents of a file put in as the standard input. The input will start by telling you how many rides there are followed by information for each ride. That information will include a name, the number of operators needed on a slow day, and the number of riders that qualifies as a heavy day. We will assume that on heavy days, one extra operator is needed. That will be followed by the number of employees. For each employee there will be a name, a number of rides they are trained on, and the names of those rides.

The last type of data in the input will be information on sample days. This will start by telling you how many samples there are. Each sample will have the name of a day, the name of the ride, and the total number of people who rode it that day. No assumptions will be made about the days or how many times each day appears.

Once the data has all been read in, the script should run through every day that there is data for, average the number of riders for each ride on that day, and list possible combinations of workers who can cover the rides that day. Any ride that does not have data for a given day can be assumed to be closed and does not need an operator.

The approach to finding possible groups of ride operators requires looping through the rides that are active on a given day and determining how many operators each one needs based on the average number of riders in the data. Our code will store this by having a single sequence with one entry for each operator needed on each ride. The length of that sequence tells us how many total operators are needed.

The combinations method is then used to pick all groupings of that many workers as our goal is to not bring in more people than we have to. For each combination, the code will run through permutations of the ride-operator list using `permutations`. It will check whether that permutation has operators who match up with rides they know how to run. If any permutation matches, that combination of operators is a possibility and it is printed.

Code for doing this is shown here.

```
def readRide(): (String, Int, Int) = {
    val name = readLine()
    val numOps = readInt()
    val heavyRiders = readInt()
    (name, numOps, heavyRiders)
}

def readEmploy(): (String, List[String]) = {
    val name = readLine()
    val num = readInt()
    val rides = List.fill(num)(readLine())
    (name, rides)
}

def readDay(): (String, String, Int) = {
    val day = readLine()
    val ride = readLine()
    val numRiders = readInt()
    (day, ride, numRiders)
}

val numRides = readInt()
val rideInfo = Array.fill(numRides)(readRide())
val numEmploys = readInt()
val employInfo = Array.fill(numEmploys)(readEmploy())
val numDays = readInt()
val daysInfo = Array.fill(numDays)(readDay())

val days = daysInfo.map(_._1).distinct
for (day <- days) {
    val thisDay = daysInfo.filter(_._1 == day)
    val rides = thisDay.map(_._2).distinct
    val operatorRides = rides.flatMap(ride => {
        val nums = thisDay.filter(_._2 == ride).map(_._3)
        val avg = nums.sum / nums.length
        val rideData = rideInfo.find(_._1 == ride).get
        Array.fill(rideData._2 + (if (avg > rideData._3) 1 else 0))(ride)
    })
    val totalOps = operatorRides.length
    for (choice <- employInfo.combinations(totalOps)) {
        var perms = operatorRides.permutations
        var works = false
        while (!works && perms.hasNext) {
            val perm = perms.next
            if ((perm, choice).zipped.forall((r, op) => op._2.contains(r)))
                works = true
        }
        if (works) {
            println(day + " : " + choice.map(_._1).mkString("", " "))
        }
    }
}
