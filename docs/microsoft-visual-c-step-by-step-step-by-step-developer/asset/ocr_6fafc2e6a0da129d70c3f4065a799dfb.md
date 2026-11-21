The following image shows the steps in the process for outputting the tree. Notice that the integers are now displayed in ascending order.

![](bbox=[0.16, 0.11, 0.77, 0.59])

# Building a binary tree class by using generics

In the following exercise, you'll use generics to define a binary tree class capable of holding almost any type of data. The only restriction is that the data type must provide a means of comparing values between different instances.

You might find the binary tree class useful in many different applications. Therefore, you'll implement it as a class library rather than as an application in its own right. You can then use this class elsewhere without having to copy the source code and recompile it. A class library is a set of compiled classes (and other types such as structures and delegates) stored in an assembly. An assembly is a file that usually has the .dll suffix. Other projects and applications can use the items in a class library by adding a reference to its assembly and then bringing its namespaces into scope by employing using directives. You'll do this when you test the binary tree class.