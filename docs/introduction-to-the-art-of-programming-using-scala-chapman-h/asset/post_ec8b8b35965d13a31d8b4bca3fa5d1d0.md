
## 15.7 Putting it Together

To see another use of recursion we want to solve a problem that we have done before using a different approach. Twice now we have included code that makes suggestions for employee schedules based on data on ridership. The work of finding schedules was done using the permutations and combinations methods on sequences. As we saw earlier in this chapter, recursion can also be used to generate permutations. It can do combinations as well.

Instead of repeating exactly what we did before, we are going to use recursion to push it a bit further. Instead of showing possible groups of employees for each day, we want to show possible schedules for a full week that include a limit on how many days each week any given ride operator is willing/able to work.

We will not repeat the entire code from chapter 14 for the various menu options. This simply shows a function that can be used to build these more complete schedule types. For this to work a daysPerWeek: Int member was added to the EmployeeData case class. You can also modify menu option 5 to call this function:

```
def recursiveBuildWeeklySchedule() {
  val daysInfo = for(y <- years; m <- y.months; d <- m.days) yield d
  val days = daysInfo.map(_.dayOfWeek).distinct
}
```

```
case class WorkerDays(name:String, numDays:Int)
case class WorkerAssigns(day:String, workerRide:List[(String, String)])
```

```
def printSchedule(schedule: List[WorkerAssigns]) {
  println("Possible Schedule:")
  println(schedule.mkString("\n"))
}
```

```
def recurByWorker(daysLeft:List[String], workerAvail:List[WorkerDays],
                  schedule:List[WorkerAssigns], workersLeft:List[String],
                  ridesNeedingOps:List[String]) {
  if(ridesNeedingOps.isEmpty) {
    recurByDay(daysLeft, workerAvail, schedule)
  } else if(workersLeft.length == ridesNeedingOps.length) {
    val worker = employeeInfo.filter(_.name == workersLeft.head).head
    for(ride <- worker.rides) {
      ridesNeedingOps.indexOf(ride) match {
        case -1 =>
        case n =>
          val newAvail = (for(w <- workerAvail) yield {
            if(w.name == worker.name) w.copy(numDays = w.numDays-1)
            else w
          }).filter(_.numDays>0)
          val newSchedule = schedule.head.copy(workerRide = (worker.name, ride) ::
            schedule.head.workerRide) :: schedule.tail
          recurByWorker(daysLeft, newAvail, newSchedule, workersLeft.tail,
            ridesNeedingOps.patch(n,Nil,1))
      }
    }
  }
}
}
```

```
def recurByDay(daysLeft:List[String], workerAvail:List[WorkerDays],
    schedule:List[WorkerAssigns]) {
  if(daysLeft.isEmpty) {
    printSchedule(schedule)
  } else {
    val day = daysLeft.head
    val thisDay = daysLeft.filter(_.dayOfWeek==day)
    val rides = thisDay.map(_.ride).distinct
    val operatorRides = rides.flatMap(ride => {
      val nums = thisDay.filter(_.ride==ride).map(_.numRiders)
      val avg = nums.sum/nums.length
      val rideData = rideInfo.find(_.name==ride).get
      Array.fill(rideData.numberOfOperators+(if(avg>rideData.heavyCount) 1 else
        0))(ride)
    })
    recurByWorker(daysLeft.tail, workerAvail, WorkerAssigns(day, Nil)::schedule,
      workerAvail.map(_.name), operatorRides)
  }
}
recurByDay(days, employeeInfo.map(e => WorkerDays(e.name, e.daysPerWeek)),
    List[WorkerAssigns])
```

This is a significantly more complex recursive function than what we looked at previously. It is worth taking some time to study what is going on. The recursion is broken into two separate functions that are nested in the primary function. The primary function does little more than pull together the information on the days and then make a call to recurByDay.

As the name implies, the recurByDay function is using days as the primary recursive argument. Each level down the call stack has one fewer elements on the daysLeft List. The base case is when daysLeft is empty. That means we have a full schedule for the week and we are ready to print it. This function borrows code from the earlier version to build up a List of ride names with multiple copies for the number of operators needed.

All of the information that comes into recurByDay, as well as other information that it figures out is passed into recurByWorker. The name here is again meant to give an image of what is going on. This function recurses through the workers, considering one worker on each call. The base case is when there are no more rides that need operators. In the recursive case the code runs through all the riders that worker is trained to operate and if any of them still need operators, one recursive branch is taken with that worker assigned to that ride. There is also a recursive branch at the end where the current worker is not assigned to work that day.

Note that the base case of recurByWorker contains a call back to recurByDay so these are MUTUALLY RECURSIVE FUNCTIONS. It is reasonably common in more complex situations, when the recursion needs to run through a space that has several different independent parameters, to break the problem up like this into different functions that handle changes in different options and depend on one another to get a complete solution.

## 15.8 End of Chapter Material

### 15.8.1 Summary of Concepts

- Recursion can be used for much more than iteration. The memory of the stack frames on the call stack allows recursive functions to call themselves more than once and try different possibilities for solving a problem.

- One of the most common examples of a recursive function that calls itself more than once is a function to generate the Fibonacci sequence. Each number in this sequence is the sum of the previous two, so this recursive function calls itself with arguments one less than the current value and two less than the current value.

- A more interesting example is the Towers of Hanoi. Here we saw that if we knew how to solve the problem with N disks, we could extend it to N + 1 disks. This and a base case constitutes a complete solution for any value of N.

- Finding the shortest path through a maze works well as a recursive problem. At each point you need to find out the distance from the different options you have. Those can be combined to give you an appropriate value for the current location.

- Sorts can also be written recursively. Any of the sorts we looked at previously can be converted to recursion, but there is not a strong motivation to do so.

- Using a recursive divide and conquer approach to sorting leads us to two other sorts that do O(n log(n)) comparisons instead of the O(n^2) from our previous sorts.
  - A merge sort repeatedly breaks the collection in two going down the call stack, then merges the sorted results as it comes back up the call stack.
  - Quicksort works by picking a pivot and putting it in the right place, then recursing on the elements that are less than the pivot as well as those that are not.

### 15.8.2 Exercises

1. Write functions that calculate Fibonacci numbers using the following approaches.
   - Using a loop with an Array or List.
   - Using a loop with three var declarations.
   - Using a recursion function that takes three arguments, but only calls itself once.

2. Write a function that will calculate the longest non-self-intersecting path through a maze.

3. Write a function that will count the number of non-self-intersecting paths through a maze.

4. Find the size of the biggest completely empty maze one can solve with the recursive search function that finishes in a minute or less.

5. The following is a function called the Ackermann function, which is significant in theoretical Computer Science. Put this into Scala and play with it a bit.

```
f(0,n) = n + 1
f(m + 1,0) = f(m,1)
f(m + 1,n + 1) = f(m,f(m + 1,n))
```

6. Write a recursive function that will build the power-set of a List. The power-set is the set of all subsets of a given set. The fact that it is a set means that we do not care about order, unlike with permutations. For example, the power set of List(1,2,3) is List(Nil, List(1), List(2), List(3), List(1,2), List(1,3), List(2,3), List(1,2,3))

7. Write a recursive function that builds combinations of a List instead of permutations. The caller should be able to specify how many elements are desired in the combination. (Hint: All combinations of all sizes are part of the power-set.)

### 15.8.3 Projects

1. If you have been doing the ray-tracing and graphics options, this project continues with that. Ray tracers can implement both reflections and transparency using recursion. If you have a function that tells you what color to draw for a particular ray, you can do reflection by recursively calling that function with the reflected ray and combining that color with the color of the reflecting surface. How much of each goes into the color depends on the fractional reflectivity of the object.

For this project you will give your objects colors, but you still will not worry about lighting. So when a ray hits an object, it gets the full color of that object unless the object is reflective. If it has reflectivity R then it gets the full color of that object unless the object is reflective. If it has reflectivity R then it gets (1 - R) of the color of that object and R of the color from the reflected ray. To add colors you need to be able to build your own colors and get the components out of colors. The java.awt.Color class has methods called getRed, getGreen, and getBlue that return the amount of each primary in a color. The values are Ints in the range of 0-255 inclusive. You can also make a new Color object by calling new Color(red:Int,green:Int,blue:Int). The values passed in must be in the same range or you will get an error.

To calculate reflection, you need the unit-normal vector for the surface you are reflecting off of. For a plane this is easy as the normal is the same everywhere. For a sphere, this is the vector from the center to the point of intersection. In both cases, you want it normalized. If you have that, the direction of the reflected ray is given by

```
\vec{r}_{reflected} = \vec{r} - 2 (\vec{r} \cdot \vec{n}) \vec{n}
```

where \vec{r} is the direction of the incoming ray and \vec{n} is the unit normal. The unit normal will also be significant for calculating lighting in a later project.

2. For this project you will write a program that solves 9x9 Sudoku puzzles. It will do this through a recursive function.

The input will be nine lines of text, each with nine characters on it. The characters will either be a space or a single digit number. You should output a board with all the blanks filled in and put spaces between the numbers to keep it readable. It turns out that most puzzles have more than one solution. You only need to provide one.
