that matches what has happened. If such a subtype exists in the libraries, use it. If not, create your own subtype.

You can also see here that the Exception can be passed a string argument. One of the main advantages of exceptions over other ways of dealing with errors is that exceptions can be informative. The ideal exception gives the programmer all the information they need to fix the error. All exceptions give you a stack trace so that you can see what line caused the exception and how that was reached. Often you need additional information to know what went wrong. In the case of a FileNotFoundException, the name of the file is critical information. If you try to access a value that is out of bounds on an Array, knowing what index was being accessed and how big the Array really was are critical pieces of information. So when you throw an exception or make a new subtype of Exception, you should make sure that it has all the information that will be needed to fix it.

# 22.3.1 try-catch-finally

Any time you open a file that was provided to you by the user, you know that something might go wrong and it might thrown an exception. To stop that exception from crashing the thread that it is running in, you tell Scala that you are going to “try” to execute some code. If an exception is thrown that you want to deal with, you should “catch” it. The try keyword is followed by the block of code that you want to try to run. After the block of code you put the catch keyword followed by a block of cases that include the handlers for different exceptions that might arise. In the case of opening a file and printing the contents, code might look like this.

```
import java.io._
try {
  val fis = new FileInputStream(args(0))
  var byte = fis.read()
  while(byte>=0) {
    print(byte+" ")
    byte = fis.read()
  }
  fis.close()
} catch {
  case ex:FileNotFoundException =>
    println("The file \"args(0)+\" could not be opened.")
  case ex:IOException =>
    println("There was a problem working with the file.")
}
```

This has two different cases in the catch. The first deals with the exception we saw before where the file could not be opened. This can happen even if the file exists if you do not have permission to read that file. The second case catches the more general IOException. This is a supertype of FileNotFoundException and represents any type of error that can occur with input and output. In this case, it would imply that something goes wrong with the reading of the file. Other than hardware errors it is hard to picture anything going wrong with this particular code because it makes no assumptions about the structure of the data in the file. It simply reads bytes until it runs out of data to read.

This code has a problem with it that would be even more significant if we were doing more interesting things with the reading. The problem arises if the file opens, but an exception occurs while it is being read. Imagine that an IOException is thrown by the fis.read()