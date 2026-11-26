# Lesson 28. Exception Handling

This lesson teaches you how to deal with extraordinary situations that disrupt the flow of a program. The lessons thus far have mostly taken an exceedingly positive approach, assuming that memory allocations will succeed, files will be found, and so on. Reality doesn’t always work that way.

In this lesson, you learn

+   - What an exception is
+   - How to handle exceptions
+   - How exception handling helps you deliver stable C++ applications

# What Is an Exception?

Say that a program allocates memory, reads and writes data, saves to a file—the works. It executes flawlessly on your awesome development environment, and you are proud of the fact that your application doesn’t leak a byte, though it manages a gigabyte! You ship your application, and the customer deploys it on a landscape of 1000 workstations. Some of the computers are 10 years old. It doesn’t take much time for the first complaint to reach you. Some users complain about an “access violation,” and others say they are getting an “unhandled exception.”

Your application was doing well inside your environment, so why all the problems now?

The fact is that the world out there is very heterogeneous. No two computers, even if they have the same hardware configuration, are alike. The software running on each computer and the state of the machine determine the amount of resources that are available at a particular time. Memory allocation that works perfectly in your environment could fail in another environment. Such failures result in exceptions.

Exceptions disrupt the normal flow of an application. After all, if there is no memory available, there may be no way your application can achieve what it set out to do. However, your application can handle an exception and display a friendly error message to the user, perform any minimal rescue operation needed, and exit gracefully.

Handling exceptions can help avoid those “unhandled exception” screens and error messages. Let’s see what tools C++ provides for dealing with exceptions.

# What Causes Exceptions?

Exceptions can be caused by external factors, such as a system with insufficient resources, or by factors internal to an application, such as a pointer that is used despite containing an invalid value or a divide-by-zero error. Some modules are designed to communicate errors by throwing exceptions to the caller.