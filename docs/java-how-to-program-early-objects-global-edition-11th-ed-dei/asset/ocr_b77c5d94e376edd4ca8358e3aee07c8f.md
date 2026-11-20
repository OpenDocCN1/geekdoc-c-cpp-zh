duces the Stack-Walking API (class StackWalker in package java.lang), which uses lambdas and streams (introduced in Chapter 17) to access method-call-stack information in a more efficient manner. You can learn more about this API at: http://openjdk.java.net/jeps/259

# 11.8 Chained Exceptions

Sometimes a method responds to an exception by throwing a different exception type that's specific to the current application. If a catch block throws a new exception, the original exception's information and stack trace are lost. Earlier Java versions provided no mechanism to wrap the original exception information with the new exception's information to provide a complete stack trace showing where the original problem occurred. This made debugging such problems particularly difficult. Chained exceptions enable an exception object to maintain the complete stack-trace information from the original exception. Figure 11.7 demonstrates chained exceptions.

```
1 // Fig. 11.7: UsingChainedExceptions.java
2 // Chained exceptions.
3
4 public class UsingChainedExceptions {
5 public static void main(String[] args) {
6 try {
7 method1();
8 }
9 catch (Exception exception) { // exceptions thrown from method1
10 exception.printStackTrace();
11 }
12 }
13
14 // call method2; throw exceptions back to main
15 public static void method1() throws Exception {
16 try {
17 method2();
18 }
19 catch (Exception exception) { // exception thrown from method2
20 throw new Exception("Exception thrown in method1", exception);
21 }
22 }
23
24 // call method3; throw exceptions back to method1
25 public static void method2() throws Exception {
26 try {
27 method3();
28 }
29 catch (Exception exception) { // exception thrown from method3
30 throw new Exception("Exception thrown in method2", exception);
31 }
32 }
33 }
```