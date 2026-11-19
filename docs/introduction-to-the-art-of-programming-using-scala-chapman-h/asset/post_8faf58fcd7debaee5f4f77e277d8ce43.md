
modified copies are not efficient, you can make a class using var for each field that needs to change.

Note that by leaving off the case keyword, you do more than just allow for var fields. You also lose the copy method, the ability to leave off new when making a new instance of the class, and the ability to do pattern matching. In general, there are many benefits to immutability so you should not take this approach without good reason.

## 10.4 Putting it Together

Now we want to use a case class along with other things that we have learned to create a small, text-based application. The application that we will write will use the Student that we defined earlier along with the classAverage function and other functions that we will write to make a grade book. This program will be run from a text menu and give us various options similar to what was done in section 8.2.

The program will also use the file handling capabilities that we have learned so that the grades of the students in the course can be saved off and then be loaded back in when we restart the program. The menu for the program will have the following options:

- 1. Add Test Grade
- 2. Add Assignment Grade
- 3. Add Quiz Grade
- 4. Print Averages
- 5. Save and Quit

The program will take a command-line argument for the file to load in. If none is given, the user will be asked how many students are in the section and their names along with the file name to save it under. When one of the first three menu options is selected, the program will list each student's name and ask for their grade. The "Print Averages" option will print out the names of each student along with their grades in each area, their average in that area, and their total average.

There is quite a bit to this program so it is worth breaking it up into different functions and then writing each of those. To do this we can outline what will happen when we run the program and use the outline to break things down then assign function names to things.

- * Startup
  - load a file (loadSection)
  - or create a section (createSection)
- * Main menu (mainMenu)
  - print the menu (printMenu)
  - act on the selection
    - add a test grade (addTest)
    - add an assignment grade (addAssignment)
- * add a quiz grade (addQuiz)
- * print the averages (printAverages)

- Save when done (saveSection)

Now that we have figured out roughly what we need to do, we can write these functions in any order that we want. In general the process of writing functions like this can be very non-linear. You should not feel any reason why you would have to go through the functions in any particular order. Often in a real project you would do things in a certain order as you figure out how to do them.

The more experience you gain, the more comfortable you will be in writing code and then you might decide to pick certain functions because they will give you functional that you can test. One of the advantages of having the REPL to fall back on is that we can load in our file and test functions one by one, seeing the results along the way. Without that, the printAverages function would prove to be extremely important to us as it would be the only way that we could see what was going on.

For our purposes we will start with createSection and saveSection. These two functions pair well together and are closely related because we have to decide how we are going to represent a section both in the memory of the computer and in the file. We will start with createSection and the way in which things are represented in the memory of the computer.

We have already created a case class called Student that can be used to represent one student in the section. We just need a bunch of them. We also need to realize that they will change over time as grades are added. It would probably be sufficient to just keep an Array[Student]. However, there are benefits to actually wrapping the array inside of a different case class like this.

```
case class Section(students:Array[Student])
```

One advantage for our purposes here is that this is a chapter on case classes and this provides yet another example of one. In general, this can also provide greater flexibility. We might decide at some point that we want to attach data to a course name, semester, instructor, etc., to each Section. Those things can not be added to a simple Array. However, they could easily be added to the case class. It also has the advantage of providing extra meaning. This is not just a random collection of Students, it represents a section of a class.

Now that we know this, we can write the createSection function. This function will prompt the user for the information that is needed to create the Section. For now that is a file name to save it to, the number of students, and the names of the students. The function will return the file name and the Section.

```
def createSection: (String, Section) = {
  println("What file would you like to save this as?")
  val fileName=readLine()
  println("How many students are in the class?")
  val numStudents=readInt()
  println("Enter the student names, one per line.")
  (fileName,Section(Array.fill(numStudents)(Student(readLine(),Nil,Nil,Nil))))
}
```

The first five lines of this function are fairly self-explanatory with prompts being printed and values being read. After that is the return tuple, which includes a call to Array.fill that has a readline in the pass-by-name parameter. This means that it not only makes the return value, it also includes the input of the names.

Now that we have created a new Section, we can consider what it will look like in a file. There are many different ways that the file could be formatted. The manner that we will pick here starts with the number of students in the class on a line. After that there are four lines for each student. They are the student's name followed by a line each with assignment, test, and quiz grades. This function can be written as follows.

```
def saveSection(fileName:String,section:Section) {
  val pw=new PrintWriter(fileName)
  pw.println(section.students.length)
  for(s <- section.students) {
    pw.println(s.name)
    pw.println(s.assignments.mkString(" "))
    pw.println(s.tests.mkString(" "))
    pw.println(s.quizzes.mkString(" "))
  }
  pw.close()
}
```

The function takes the file name and the Section. It then makes a PrintWriter with the fileName, which is closed at the end of the function, and prints the needed information. The use of mkString on the different Lists makes the code for doing this much shorter.

As you are writing these functions, you need to test them. One way to do that is to load them into the REPL and call them. Another way is to end the script with calls to them. At this point, the end of the script might look something like the following.

```
val (fileName,section)=createSection
saveSection(fileName,section)
```

This comes after the definition of both the case classes and the different functions. If you run the script with this in it, you should be prompted for the information on the Section and after you enter the script should stop. You can then look at the file that you told it to save as and make sure it looks like what you would expect.

We will hold the loadSection function until the end and go into the main functionality with mainMenu and printMenu. You can write them in the following way.

```
def printMenu {
  println("""Select an option:
1. Add Test Grade
2. Add Assignment Grade
3. Add Quiz Grade
4. PrintAverages
5. Save and Quit""")
}
```

```
def mainMenu(section:Section) {
  var done=false
  do {
    printMenu()
    option=readInt()
    option match {
      case 1 => addTest(section)
      case 2 => addAssignment(section)
      case 3 => addQuiz(section)
      case 4 => printAverages(section)
      case 5 => println("Goodbye!")
      case _ => println("Invalid option. Try again.")
    }
  } while(option!=5)
}
```

You can not test this code yet because mainMenu calls four other functions that have not been written yet. Once we have those written, we can put a call to mainMenu at the end of the script right before the call to saveSection.

The three different add functions will all look pretty much the same. We will only show the addTest function and let you figure out the others. It is worth thinking a bit about how that function will work. The Student type is immutable. All the fields in the case class are vals so they can not be changed. The String and the three different List[Int] values are all immutable once a Student is created, it is set forever. Fortunately, the Student type stores the Students in an Array. This means we can change what Student objects are being referred to. We can use the copy capabilities of the case class to make new instances that are almost the same except for small variations. Using this, the addTest function could be written in the following way.

```
def addTest(section:Section) {
  for(i <- 0 until section.students.length) {
    println("Enter the grade for "+section.students(i).name+". ")
    section.students(i).grade =
      copy(quizzes=readInt() :: section.students(i).quizzes)
  }
}
```

This code works just fine, but it is a bit verbose because we have to type in section.students(i) so many times. We have to have the index because we need to be able to do the assignment to an element of the Array. The section.students(i) before the equals sign in the assignment is hard to get rid of because we have to mutate that value in the design of this code. The code could be shortened with appropriate use of imports, but there is another, more interesting solution.

```
def addTest(section:Section) {
  for(s,i <- section.students.zipWithIndex) {
    println("Enter the grade for "+s.name+". ")
    section.students(i).s.copy(tests=readInt() :: s.tests)
  }
}
```

This version uses zipWithIndex and a pattern on the tuple to give us both a short name for the student, s, and an index into the array, i. Both of these are equally correct so use the one that makes more sense to you and duplicate it for assignments and quizzes.

The next function in the menu is printAverages. A very basic implementation of this would just print student names and the course average. However, it could be helpful to see all the grades and the partial averages as well. That is what is done in this version.

```
def printAverages(section:Section) {
  for(s <- section.students) {
    println(s.name)
    val assnAve=if(s.assignments.isEmpty) 0.0
      else s.assignments.sum/s.assignments.length
    println(s.assignments.mkString("Assignments:"," "," = "+assnAve))
    val quizAve=if(s.quizzes.length<2) 0.0
```
