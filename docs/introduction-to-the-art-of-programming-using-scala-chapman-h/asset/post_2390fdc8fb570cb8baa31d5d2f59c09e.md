
specified InputStream. Much of the code we will use with streams will be reading binary data instead of text data, but you should know that this option exists.

## 22.3 Exceptions

If you run one of the scripts and provide a name for the input file that is not valid you will get something that looks somewhat like the following.

```
java.io.FileNotFoundException: nothere.txt (No such file or directory)
 at java.io.FileInputStream.open(Native Method)
 at java.io.FileInputStream.<init>(FileInputStream.java:138)
 at java.io.FileInputStream.<init>(FileInputStream.java:97)
 at Main$$anon$1.<init>(ReadBytes.scala:3)
 at Main.main(ReadBytes.scala:1)
 at Main.main(ReadBytes.scala)
 ...
```

You have probably seen quite a few outputs like this in working with Scala. This is a stack trace and it was printed out because something bad happened that caused the program to throw an exception. To this point we have generally ignored exceptions and expected the user or the computer to behave in a way that would allow the program to run without errors. It is time to learn how to deal with these situations instead of ignoring them and hoping they will not occur.

Exceptions are meant to occur in exceptional circumstances, such as when there is an error. In the example above, you can see that it was a java.io.FileNotFoundException that occurred. This should make sense given that we tried to open a file that was not there. Real applications need to be able to deal with this. For example, if a user specified a file that did not exist, the program should tell the user this and perhaps ask for an alternate file. It should not crash. In order to prevent the crash, we need a construct that has the ability to execute some alternate code when an exception occurs. The construct for doing this is the try/catch.

To understand this construct, it helps to have some terminology. The act of raising an exception is described by the term “throw”. You can use the throw keyword to indicate when an exception occurs in your own code. Here we demonstrate this in the REPL.

```
scala> throw new Exception("Testing")
java.lang.Exception: Testing
 at .<init>(<console>:8)
 at .<init>(<console>)
 at .<init>(<console>:11)
 at .<init>(<console>)
 ...
```

You can throw any subtype of the java.lang.Throwable class. The two immediate subtypes of this are java.lang.Error and java.lang.Exception. Typically an Error represents something that you will not be able to recover from. An Exception is something that you should consider dealing with. While this example throws an instance of Exception itself, that is not something you should do normally. Instead, you should throw a subtype that matches what has happened. If such a subtype exists in the libraries, use it. If not, create your own subtype.

You can also see here that the Exception can be passed a string argument. One of the main advantages of exceptions over other ways of dealing with errors is that exceptions can be informative. The ideal exception gives the programmer all the information they need to fix the error. All exceptions give you a stack trace so that you can see what line caused the exception and how that was reached. Often you need additional information to know what went wrong. In the case of a FileNotFoundException, the name of the file is critical information. If you try to access a value that is out of bounds on an Array, knowing what index was being accessed and how big the Array really was are critical pieces of information. So when you throw an exception or make a new subtype of Exception, you should make sure that it has all the information that will be needed to fix it.

### 22.3.1 try-catch-finally

Any time you open a file that was provided to you by the user, you know that something might go wrong and it might throw an exception. To stop that exception from crashing the thread that it is running in, you tell Scala that you are going to “try” to execute some code. If an exception is thrown that you want to deal with, you should “catch” it. The try keyword is followed by the block of code that you want to try to run. After the block of code you put the catch keyword followed by a block of cases that include the handlers for different exceptions that might arise. In the case of opening a file and printing the contents, code might look like this.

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

This code has a problem with it that would be even more significant if we were doing more interesting things with the reading. The problem arises if the file opens, but an exception occurs while it is being read. Imagine that an IOException is thrown by the fis.read() call in the while loop because something happens to the file. The exception causes the try block to stop and control jumps down to the proper case in the catch. After the code in that case is executed, the program continues with whatever follows the catch block. This means that the code in the try block after the location where the exception occurs is never executed. This is a problem, because that code included the closing of the file. Failure to close files can be a significant problem for large, long-running programs as any given program is only allowed to have so many files open at a given time.

What we need to fix this problem is a way where we can specify a block of code that will run after a try block regardless of what happens in the try block. This is done with a finally block. You can put a finally block after a catch block or directly after a try block. To do our file reading problem correctly we could use the following code.

```
import java.io._

try {
  val fis = new FileInputStream(args(0))
  try {
    var byte = fis.read()
    while(byte>0) {
      print(byte.toChar)
      byte = fis.read()
    }
  } catch {
    case ex:IOException =>
      println("There was a problem working with the file.")
  } finally {
    fis.close()
  }
} catch {
  case ex:FileNotFoundException =>
    println("The file "args(0)+" could not be opened.")
}
```

This has one try block that contains everything, and inside of that is another try block that reads the file with a finally for closing the file. This is a bit verbose. We will see shortly how we can set things up so that we do not have to repeat this.

As with nearly every other construct in Scala, the try-catch-finally has a value and can be used as an expression. If the try block executes without throwing an exception then the value will be that of the try block. If an exception is thrown and caught, the value of the whole expression is the value of the catch for that case. Any value for finally is ignored as finally is typically used for clean-up, not part of the normal computation.

There is also the possibility that the try block executes and throws an exception that is not caught. In this situation the value of the full try expression is Nothing. You might remember this type from figure 19.1. It is at the very bottom of the type diagram. The Nothing type is a subtype of everything else. There are no instances of Nothing. It is mostly used by the type inference system. When trying to figure out the type of a complex expression with multiple possible return values, Scala picks the lowest type in the hierarchy that is a supertype of all the possibilities. Since a try can throw an exception that is not caught, it is almost always possible for it to produce a Nothing. The fact that Nothing is at the base of the type hierarchy means that it does not impact the inferred type.

If you use a try-catch-finally as an expression, you have to be careful of the types of the last expressions in each of the different cases of the catch. In particular, you probably do
