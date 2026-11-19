not want the last thing in any of the cases to be a print statement. Calls like `println` have a return type of `Unit`. Unless all the options are `Unit`, the inferred type will almost certainly be `AnyVal` or `Any`. Those are types that do not provide you with significant functionality. The `catch` cases of a `try` that is used as an expression probably should not print anything. If it should be an expression, then it should communicate results with a return value instead of through side effects.

# 22.3.2 Effect of Exceptions

So far we have treated an uncaught exception as causing the thread to terminate. This is not really the case. When an exception is thrown in a method/function, it causes execution of the current block to stop and control jumps either to the `catch` of an enclosing `try` block, or out of that method/function all together. If there is not an enclosing `try`, or if the `catch` on that `try` does not have a `case` for the exception that was thrown, the exception will pop up the stack to the method that called the current function. If the call point in that function is in a `try` block, the `cases` for that `try` block are checked against the exception. This process continues up the call stack until either a `case` is found that matches the exception or the top of the stack is reached and the thread terminates.

The fact that exceptions propagate up the call stack means that you often do not catch them at the place where they originate. Instead, you should catch exceptions at a place in the code where you know how to deal with them. Often this is several calls above the one that caused the exception to occur.

# 22.3.3 Loan Pattern

The need to double nest `try` expressions with a `finally` to properly handle closing a file is enough of a pain that it would prevent most programmers from putting in the effort to do it. This same problem existed in Java so they altered the language with an enhanced `try`-`catch` in Java 7. The syntax of Scala lets you streamline this code without altering the language by making it easy to implement the _loan pattern_ [9]. Here is code that does the reading we have been doing in this way.

```
import java.io._
def useFileInputStream[A](fileName:String)(body:FileInputStream=>A) = {
  val fis = new FileInputStream(fileName)
  try {
    body(fis)
  } finally {
    fis.close()
  }
}
```

```
try {
  useFileInputStream(args(0)) { fis =>
    var byte = fis.read()
    while(byte>=0) {
      print(byte+" ")
      byte = fis.read()
    }
    println()
  }
} catch {
```