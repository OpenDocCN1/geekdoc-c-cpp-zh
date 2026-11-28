```
class PrintProgressMark(val mark: Char,
val delay: Int) extends Thread {
private var mark_ = mark
private var delay_ = delay
private var i = 0
private val max = 100
override def run(): Unit = {
try {
while (i <= max) {
print(mark_)
i += 1
Thread.sleep(delay_)
}
} catch {
case ex : InterruptedException => return
}
}
}

object threadExample {
def main(args: Array[String]) {
new PrintProgressMark('+', 40).start
new PrintProgressMark('*', 100).start
}
}
```

# Figure 7.1 Creating a threaded application by extending class Thread.

and exits immediately. Figure 7.1 shows how one can construct a threaded class by extending class Thread. This is a two-threaded program that prints at different rates one hundred times the symbols “+” and “*” and which is based on a Java program presented in [6].

Each thread is created by constructing an object of Thread or, in this case, an object of a class that subclasses Thread. Method start should be called when a thread is ready to run. In our case, the Thread objects are immediately ready to run. Method sleep suspends execution of a thread for a specific amount of time. The time is expressed in either milliseconds or milliseconds plus nanoseconds. In other words, this time takes either one or two arguments. In the first case, the argument is a time interval expressed in milliseconds while in the second case it is a time interval expressed in nanoseconds (milliseconds plus nanoseconds). Method sleep may throw an InterruptedException exception and this is the reason we have to use a try command. When this program runs, its output will look as follows:

> ********************************************************************...*

Note that where there is one “*” it is followed by either two or three “+” symbols.