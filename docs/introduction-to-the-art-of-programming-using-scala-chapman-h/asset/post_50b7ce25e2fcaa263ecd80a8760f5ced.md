
class TestArrayStack {
  var stack: Stack[Int] = null

  @Before def initStack {
    stack = new ArrayStack[Int]
  }

  @Test def emptyOnCreate {
    assertTrue(stack.isEmpty)
  }

  @Test def nonEmptyOnPush {
    stack.push(5)
    assertFalse(stack.isEmpty)
  }

  @Test def pushPop {
    stack.push(5)
    assertEquals(5, stack.pop)
  }

  @Test def pushPopPushPop {
    stack.push(5)
    assertEquals(5, stack.pop)
    stack.push(3)
    assertEquals(3, stack.pop)
  }

  @Test def pushPushPopPop {
    stack.push(5)
    stack.push(3)
    assertEquals(3, stack.pop)
    assertEquals(5, stack.pop)
  }

  @Test def push100Pop100 {
    val nums = Array.fill(100)(util.Random.nextInt)
    nums.foreach(stack.push(_))
    nums.reverse.foreach(assertEquals(_, stack.pop))
  }
}

These tests are incomplete. It is left as an exercise for the student to come up with and implement additional tests.

With these tests written now we just need to run them and make certain that our implementation passes all the tests. If you select a run option for that file in Eclipse, you should have an option for “JUnit Test”. If you select that, you should see something similar to what is shown in figure 24.5. This shows the six tests from above all passing. When everything passes, we get a green bar. If any tests fail there would be a red bar and the tests that fail would be shown in red. You can click on failed tests to find out what assert caused them to fail.

Similar tests can be written for our queue. They might look like the following.

```
package test.scalabook.adt
```

![](img/ac77fa5629f6b6775571d77945ea990e_681_0.png)

FIGURE 24.5: This is what Eclipse shows when a JUnit test is run and all tests are passed. A green bar means that everything is good. If you get a red bar then one or more tests have failed and they will be listed for you.

```
import org.junit._
import org.junit.Assert._
import scalabook.adt._

class TestArrayQueue {
  var queue: Queue[Int] = null

  @Before def initQueue {
    queue = new ArrayQueue[Int]
  }

  @Test def emptyOnCreate {
    assertTrue(queue.isEmpty)
  }

  @Test def nonEmptyOnEnqueue {
    queue.enqueue(5)
    assertFalse(queue.isEmpty)
  }

  @Test def enqueueDequeue {
    queue.enqueue(5)
    assertEquals(5, queue.dequeue)
  }

  @Test def enqueueDequeueEnqueueDequeue {
    queue.enqueue(5)
    assertEquals(5, queue.dequeue)
    queue.enqueue(3)
    assertEquals(3, queue.dequeue)
  }

  @Test def enqueueEnqueueDequeueDequeue {
    queue.enqueue(5)
    queue.enqueue(3)
    assertEquals(5, queue.dequeue)
    assertEquals(3, queue.dequeue)
  }

  @Test def enqueue100Dequeue100 {
    val nums = Array.fill(100)(util.Random.nextInt)
    nums.foreach(queue.enqueue(_))
    nums.foreach(assertEquals(_, queue.dequeue))
  }
}
```

You can check these as well and see that our array-based implementation of a queue passes all of these tests.

## 24.7.3 Test Suites

The purpose of automated testing is to make it easy to run all the tests regularly during development. Having the ability to run all of your tests on a regular basis makes you more confident when you go to make changes to your code. If you run the tests and they pass, then make a change and one or more fail, you know exactly what caused the failure and it will be easier to locate and diagnose.

Unfortunately, going through every test class and running it would be just as much of a pain as going through a large number of objects that have a main defined for testing. To consolidate your test runs, you can make a test suite. This lets you specify a group of different classes that contain test code that should be run together. To build a test suite you make a class and annotate it with the @RunWith and @Suite.SuiteClasses annotations. Here is an example of a suite that contains the two tests we just wrote.

```
package test
import org.junit.runner.RunWith
import org.junit.runners.Suite
@RunWith(classOf[Suite])
@Suite.SuiteClasses(Array(
  classOf[scalabook.adt.TestArrayStack],
  classOf[scalabook.adt.TestArrayQueue],
  classOf[scalabook.util.TestRPNCalc]
))
class AllTests
```

Note that the class does not actually contain anything at all. It is the annotations that tell JUnit all the work that should be done here. As we add more test classes, we will also add them to our suite.

## 24.7.4 Test-Driven Development

Unit tests are a central part of an approach to development called “Test Driven Development” (TDD). This style of development is highlighted by the idea that you write tests for code before you write the actual code. In a TDD environment, a programmer who wants to write a new class would create the class and put in blank methods which have just enough code to get the class to compile. Methods that return a value are set to return default values such as null, 0, or false. No logic or data is put in. After that, the developer writes a basic test for the class and runs the test to see that it fails. Then just enough code is added to make that test pass. Once all existing tests pass, another test is written which fails and this process is repeated until a sufficient set of tests have been written to demonstrate that the class must meet the desired requirements in order to pass them all.

While the textbook does not follow a TDD approach, there are some significant benefits to it. The main one is that it forces a developer to take small steps and verify that everything works on a regular basis. It also gives you a feeling of security when you are making changes because generally feeling confident that if you make a change which breaks something, it will immediately manifest as a red bar in testing. This can be important for novice programmers who often leave large sections of code in comments because they are afraid to delete them in case something goes wrong. For this reason, the literature on TDD refers to tests as giving you the “courage” to make changes.

There is a lot more to unit testing that we have not covered here. Interested readers are encouraged to look at the JUnit website or look into Scalable testing frameworks such as ScalaCheck and ScalaTest. Full development needs more than just unit testing as well. Unit tests, by their nature, ensure that small pieces of code work alone. To feel confident in a whole application, you need to test the parts working together. This is called integration testing and it too is done on a fairly regular basis in TDD.

## 24.8 RPN Calculator

A classic example usage of a stack is the Reverse Polish Notation (RPN) calculator. In RPN mode, operations are entered after the values that they operate on. This is also called post-fix notation. The RPN representation of “2 + 3” is “2 3 +” While this might seem like an odd way to do things, it has one very significant advantage, there is no need for parentheses to help specify order of operation. Using standard notation, also called in-fix notation, the expressions “2 + 3 * 5” and “5 * 3 + 2” are both 17 because multiplication occurs before addition, regardless of the order things are written. If you want the addition to happen first, you must specify that with parentheses, “(2 + 3) * 5”. Using post-fix notation, we can say “3 5 2 + *” to get 17 or “2 3 5 + *” if we want the addition to happen first so we get 25. This lack of parentheses can significantly reduce the length of complex expressions which can be appealing when working on such things.

The evaluation of a post-fix expression can be done quite easily with a stack that holds the numbers being worked. Simply run through the expression and for each element you do one of the following. If it is a number, you push that number onto the stack. If it is an operator, you pop two elements from the stack, perform the proper operation on them, and then push the result back on the stack. At the end there should be one value on the stack which represents the final result. We could implement this basic functionality using the following object.

```
object RPNCalc {
  def apply(args: Seq[String]): Double = {
    val stack = new ArrayStack[Double]
    for (arg <- args; if (arg.nonEmpty)) arg match {
      case "+" => stack.push(stack.pop + stack.pop)
      case "*" => stack.push(stack.pop * stack.pop)
      case "-" => val tmp = stack.pop; stack.push(stack.pop - tmp)
      case "/" => val tmp = stack.pop; stack.push(stack.pop / tmp)
      case x => stack.push(x.toDouble)
    }
    stack.pop
  }
}
```

These arguments are passed in as a sequence that is traversed using a for loop. The subtract and divide operators are slightly different from those for addition and multiplication simply because they are not commutative, the order of their operands matters. This code also assumes that anything that is not one of the four operators is a number.

There are a few options that would be nice to add to this basic foundation. For example, it would be nice to have a few other functions beyond standard four arithmetic operations. It would also be nice to have support for variables so that not every value has to be a literal numeric value. A final object that supports these additions is shown here.

```
package scalabook.util

import scalabook.adt.ArrayStack
```

```
object RPNCalc {
  def apply(args: Seq[String], vars: collection.Map[String, Double]): Double = {
    val stack = new ArrayStack[Double]
    for (arg <- args; if (arg.nonEmpty)) arg match {
      case "+" => stack.push(stack.pop + stack.pop)
      case "*" => stack.push(stack.pop * stack.pop)
      case "-" => val tmp = stack.pop; stack.push(stack.pop - tmp)
      case "/" => val tmp = stack.pop; stack.push(stack.pop / tmp)
      case "sin" => stack.push(math.sin(stack.pop))
      case "cos" => stack.push(math.cos(stack.pop))
      case "tan" => stack.push(math.tan(stack.pop))
      case "sqrt" => stack.push(math.sqrt(stack.pop))
      case v if (v(0).isLetter) => stack.push(try { vars(v) } catch { case ex => 0.0 })
      case x => stack.push(try { x.toDouble } catch { case ex => 0.0 })
    }
    stack.pop
  }
}
```

This has added the three main trigonometric functions along with a square root function. These operations pop only a single value, apply the function, and push back the result. This code also includes an extra argument of type Map[String,Double] to store variables. By name, In this case, the scala.collection.Map type is used. This is a supertype to both the mutable and immutable maps. This code does not care about mutability so this provides additional flexibility. Lastly, some error handling was added so that if a value comes in that is neither a number, nor a valid variable, we push 0.0 to the stack.
