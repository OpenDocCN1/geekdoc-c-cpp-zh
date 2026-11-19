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
    }
  }
}
```