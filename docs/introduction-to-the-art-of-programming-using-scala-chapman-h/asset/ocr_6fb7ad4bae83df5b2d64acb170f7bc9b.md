![](bbox=[0.292, 0.063, 0.703, 0.423])

# FIGURE 17.4: Dialog for making a new Scala project.

name and click “Finish”. The default options should work well enough for our purposes at this point.

For this example we will make a project called “ScalaBook” that will be used for all the code written in the remainder of the book. You can pick a different name if you like. Just keep in mind that projects are intended to be groupings of fairly large groups of code. Do not make a new project for every little ten-line program you write. You make a new project when you truly have a project to be working on.

Inside of a project you need to organize your code into packages. We first ran into packages back in chapter 9 when we had to start importing code from the standard library packages. Now we are going to start making our own packages. When writing applications, it is considered poor style to not use packages. If you do not specify a package, your code is put into what is called the DEFAULT PACKAGE.

To make your code part of a package all you technically have to do is put in a `package` statement. This can be done in two ways. If you put a `package` statement at the top of the file, all the code that appears in the file will be part of that package. This style is adopted from Java. Scala packages have true nesting though and you can follow a `package` declaration with a code block and all the code inside the curly braces of that block will be in the package. In this book we will typically use the former approach, primarily for purposes of organizing code.

In Java, `packages` are also directories and when code goes in a `package` you have to have it in a directory with the same name as the `package`. While this is not required in Scala, it is recommended because it makes it easier to find the code you want. This is part of the reason that in this book we will adhere to the Java style. When you make `packages` in Eclipse the corresponding directories are automatically created for you.

We will go ahead and make our first `package` for putting our first bits of code into. To