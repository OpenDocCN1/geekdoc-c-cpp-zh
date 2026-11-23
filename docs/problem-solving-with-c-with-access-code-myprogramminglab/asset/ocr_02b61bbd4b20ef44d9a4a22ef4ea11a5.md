current example has only one catch block. A common name for a catch-block parameter is e, but you can use any legal identifier in place of e.

Let's see how the catch block in Display 16.2 works. When a value is thrown, execution of the code in the try block ends and control passes to the catch block (or blocks) that are placed right after the try block. The catch block from Display 16.2 is reproduced here:

```
catch(int e)
{
   cout << e << " donuts, and No Milk!\n"
      << "Go buy some milk.\n";
}
```

When a value is thrown, the thrown value must be of type int in order for this particular catch block to apply. In Display 16.2, the value thrown is given by the variable donuts, and since donuts is of type int, this catch block can catch the value thrown.

Suppose the value of donuts is 12 and the value of milk is 0, as in the second sample dialogue in Display 16.2. Since the value of milk is not positive, the throw statement within the if statement is executed. In that case, the value of the variable donuts is thrown. When the catch block in Display 16.2 catches the value of donuts, the value of donuts is plugged in for the catch-block parameter e and the code in the catch block is executed, producing the following output:

```
12 donuts, and No Milk!
Go buy some milk.
```

If the value of donuts is positive, the throw statement is not executed. In this case, the entire try block is executed. After the last statement in the try block is executed, the statement after the catch block is executed. Note that if no exception is thrown, then the catch block is ignored.

This makes it sound like a try-throw-catch setup is equivalent to an if-else statement. It almost is equivalent, except for the value thrown. A try-throw-catch setup is similar to an if-else statement with the added ability to send a message to one of the branches. This does not sound much different from an if-else statement, but it turns out to be a big difference in practice.

To summarize in a more formal tone, a try block contains some code that we are assuming includes a throw statement. The throw statement is normally executed only in exceptional circumstances, but when it is executed, it throws a value of some type. When an exception (a value like donuts in Display 16.2) is thrown, that is the end of the try block. All the rest of the code in the try block is ignored and control passes to a suitable catch block. A catch block applies only to an immediately preceding try block. If the exception is thrown, then that exception object is plugged in for the catch-block parameter, and the statements in the catch block are executed. For example, if you look at the dialogues in Display 16.2, you will see that as soon as the user