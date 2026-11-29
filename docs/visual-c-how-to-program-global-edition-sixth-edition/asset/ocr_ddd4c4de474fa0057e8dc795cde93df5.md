+   - If the try block executes successfully, the finally block executes immediately after the try block terminates—either by reaching the block’s closing brace or if a return statement executes in the block.

+   - If an exception occurs in the try block, the finally block executes immediately after a catch block completes—either by reaching the block’s closing brace or if a return statement executes in the block.

+   - If there is no catch block, if the exception is not caught by a catch block associated with the try block, or if a catch block associated with the try block throws an exception itself, the finally block executes before the exception is processed by the next enclosing try block, which could be in the calling method.

By placing the resource-release code in a finally block, we ensure that even if the program terminates due to an unhandled exception, the resource will be deallocated. Local variables in a try block cannot be accessed in the corresponding finally block. For this reason, variables that must be accessed in both a try block and its corresponding finally block should be declared before the try block.

> **Error-Prevention Tip 13.3**
> A finally block typically contains code to release resources acquired in the corresponding try block, which makes the finally block an effective mechanism for eliminating resource leaks.

> **Performance Tip 13.1**
> As a rule, resources should be released as soon as they’re no longer needed in a program. This makes them available for reuse promptly.

If one or more catch blocks follow a try block, the finally block is optional. However, if no catch blocks follow a try block, a finally block must appear immediately after the try block. If any catch blocks follow a try block, the finally block (if there is one) appears after the last catch block. Only whitespace and comments can separate the blocks in a try statement.

# 13.5.2 Demonstrating the finally Block

The app in Fig. 13.4 demonstrates that the finally block always executes, regardless of whether an exception occurs in the corresponding try block. The app consists of method Main (lines 8–47) and four other methods that Main invokes to demonstrate finally. These methods are DoesNotThrowException (lines 50–67), ThrowExceptionWithCatch (lines 70–89), ThrowExceptionWithoutCatch (lines 92–108) and ThrowExceptionCatchRethrow (lines 111–136).

```
1 // Fig. 13.4: UsingExceptions.cs
2 // finally blocks always execute, even when no exception occurs.
3
4 using System;
5
```