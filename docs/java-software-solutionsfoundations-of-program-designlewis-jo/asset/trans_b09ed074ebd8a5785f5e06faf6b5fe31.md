

### KEY CONCEPT
投入设计的努力既至关重要又具有成本效益。

During software design, alternatives need to be considered and explored. Often, the first attempt at a design is not the best solution. Fortunately, changes are relatively easy to make during the design stage.

在软件设计期间，需要考虑和探索替代方案。通常，设计的第一次尝试并不是最佳解决方案。幸运的是，在设计阶段进行更改相对容易。

Implementation is the process of writing the source code that will solve the problem. More precisely, implementation is the act of translating the design into a particular programming language. Too many programmers focus on implementation exclusively when actually it should be the last creative of all development activities. The important decisions should be made when establishing the requirements and creating the design.

实现是编写将解决问题的源代码的过程。更准确地说，实现是将设计转换为特定编程语言的行为。太多的程序员只关注实现，而实际上它应该是所有开发活动中最后的创造性活动。重要的决策应在确定需求和创建设计时做出。

Testing is the act of ensuring that a program will solve the intended problem given all the constraints under which it must perform. Testing includes running a program multiple times with various inputs and carefully scrutinizing the results. But it means far more than that. We revisit the issues related to testing in Section 7.9.

测试是确保程序在必须在其下执行的所有约束条件下能够解决预期问题的行为。测试包括使用各种输入多次运行程序并仔细审查结果。但它的含义远不止于此。我们将在第 7.9 节重新讨论与测试相关的问题。

## SELF-REVIEW QUESTIONS (see answers in Appendix N)

## 自我复习问题（参见附录 N 中的答案）

- SR 7.1 Name the four basic activities that are involved in a software development process.

- SR 7.1 说出软件开发过程中涉及的四项基本活动。

- SR 7.2 Who creates/specifies software requirements, the client or the developer? Discuss.

- SR 7.2 谁创建/指定软件需求，是客户还是开发人员？讨论。

- SR 7.3 Compare and contrast the four basic development activities presented in this section with the five general problem-solving steps presented in Section 1.6.

- SR 7.3 比较和对比本节介绍的四项基本开发活动与第 1.6 节介绍的五个一般问题解决步骤。

## 7.2 Identifying Classes and Objects

## 7.2 识别类和对象

A fundamental part of object-oriented software design is determining the classes that will contribute to the program. We have to carefully consider how we want to represent the various elements that make up the overall solution. These classes determine the objects that we will manage in the system.

面向对象软件设计的一个基本部分是确定将为程序做出贡献的类。我们必须仔细考虑如何表示构成整体解决方案的各种元素。这些类决定了我们将在系统中管理的对象。

One way to identify potential classes is to identify the objects discussed in the program requirements. Objects are generally nouns. You literally may want to scrutinize a problem description, or a functional specification if available, to identify the nouns found in it. For example, Figure 7.1 shows part of a problem description with the nouns circled.

识别潜在类的一种方法是识别程序需求中讨论的对象。对象通常是名词。你可能确实想要仔细审查问题描述，或（如果可用）功能规格说明，以识别其中的名词。例如，图 7.1 显示了带有圈出名词的问题描述的一部分。

Of course, not every noun in the problem specification will correspond to a class in your program. This activity is just a starting point that allows you to think about the types of objects a program will manage.

当然，问题规格说明中的每个名词都不一定会对应程序中的一个类。这项活动只是一个起点，让你思考程序将管理的对象类型。

### KEY CONCEPT
The nouns in a problem description may indicate some of the classes and objects needed in a program.

### 关键概念
问题描述中的名词可能指示程序所需的一些类和对象。

![](img/1efaab5d34a978460f04ec9facb45c1a_328_0.png)

### FIGURE 7.1 A partial problem description with the nouns circled

### 图 7.1 带有圈出名词的部分问题描述

Remember that a class represents a group of objects with similar behavior. A plural noun in the specification, such as products, may indicate the need for a class that represents one of those items, such as Product. Even if there is only one of a particular kind of object needed in your system, it may best be represented as a class.

请记住，类表示一组具有相似行为的对象。规格说明中的复数名词，例如 products，可能表示需要一个表示这些项目之一的类，例如 Product。即使系统中只需要某一特定类型的一个对象，最好也可以将其表示为一个类。

Classes that represent objects should generally be given names that are singular nouns, such as Coin, Student, and Message. A class represents a single item from which we are free to create as many instances as we choose.

表示对象的类通常应命名为单数名词，例如 Coin、Student 和 Message。类表示一个单一项目，我们可以自由地从中创建任意数量的实例。

Another key decision is whether to represent something as an object or as a primitive attribute of another object. For example, we may initially think that an employee's salary should be represented as an integer, and that may work for much of the system's processing. But upon further reflection we might realize that the salary is based on the person's rank, which has upper and lower salary bounds that must be managed with care. Therefore the final conclusion may be that we'd be better off representing all of that data and the associated behavior as a separate class.

另一个关键决定是是否将某事物表示为对象，或表示为另一个对象的原始属性。例如，我们最初可能认为员工的工资应表示为整数，这对于系统的大部分处理可能有效。但经过进一步思考，我们可能会意识到工资基于个人的职级，该职级有上下工资界限，必须小心管理。因此，最终结论可能是，我们最好将所有这些数据和相关行为表示为一个单独的类。

Given the needs of a particular program, we want to strike a good balance between classes that are too general and those that are too specific. For example, it may complicate our design unnecessarily to create a separate class for each type of appliance that exists in a house. It may be sufficient to have a single Appliance class, with perhaps a piece of instance data that indicates what type of appliance it is. Then again, it may not. It all depends on what the software is intended to accomplish.

鉴于特定程序的需求，我们希望在过于通用的类和过于具体的类之间取得良好的平衡。例如，为房屋中存在的每种电器创建单独的类可能会不必要地使我们的设计复杂化。只需有一个 Appliance 类，可能带有一个指示电器类型的实例数据，就足够了。然后，也许不足够。这完全取决于软件旨在完成什么。

In addition to classes that represent objects from the problem domain, we likely will need classes that support the work necessary to get the job done. For example, in addition to Member objects, we may want a separate class to help us manage all of the members of a club.

除了表示问题领域中对象的类之外，我们可能还需要支持完成工作所必需的工作的类。例如，除了 Member 对象之外，我们可能希望有一个单独的类来帮助我们管理俱乐部的所有成员。

Keep in mind that when producing a real system, some of the classes we identify during design may already exist. Even if nothing matches exactly, there may be an old class that's similar enough to serve as the basis for our new class. The existing class may be part of the Java standard class library, part of a solution to a problem we've solved previously, or part of a library that can be bought from a third party. These are all examples of software reuse.

请记住，在生产真实系统时，我们在设计期间识别的一些类可能已经存在。即使没有完全匹配的，可能有一个足够相似的旧类可以作为我们新类的基础。现有类可能是 Java 标准类库的一部分，是我们以前解决过的问题的解决方案的一部分，或是可以从第三方购买的库的一部分。这些都是软件复用的示例。

## Assigning Responsibilities

## 分配职责

Part of the process of identifying the classes needed in a program is the process of assigning responsibilities to each class. Each class represents an object with certain behaviors that are defined by the methods of the class. Any activity that the program must accomplish must be represented somewhere in the behaviors of the classes. That is, each class is responsible for carrying out certain activities, and those responsibilities must be assigned as part of designing a program.

识别程序所需类的过程的一部分是为每个类分配职责。每个类表示一个具有由类方法定义的某些行为的对象。程序必须完成的任何活动都必须在类的行为的某个地方得到表示。也就是说，每个类负责执行某些活动，这些职责必须作为设计程序的一部分来分配。

The behaviors of a class perform actions that make up the functionality of a program. Thus we generally use verbs for the names of behaviors and the methods that accomplish them.

类的行为执行构成程序功能的操作。因此，我们通常使用动词作为行为名称和完成它们的方法的名称。

Sometimes it is challenging to determine which is the best class to carry out a particular responsibility. Consider multiple possibilities. Sometimes such analysis makes you realize that you could benefit from defining another class to shoulder the responsibility.

有时，确定哪个类最适合承担特定职责是具有挑战性的。考虑多种可能性。有时，这种分析会让你意识到，定义另一个类来承担职责可能会有所帮助。

It's not necessary in the early stages of a design to identify all the methods that a class will contain. It is often sufficient to assign primary responsibilities and consider how those responsibilities translate to particular methods.

在设计的早期阶段，不需要识别类将包含的所有方法。通常，分配主要职责并考虑这些职责如何转化为特定方法就足够了。

## SELF-REVIEW QUESTIONS (see answers in Appendix N)

## 自我复习问题（参见附录 N 中的答案）

- SR 7.4 How can identifying the nouns in a problem specification help you design an object-oriented solution to the problem?

- SR 7.4 识别问题规格说明中的名词如何帮助你为问题设计面向对象的解决方案？

- SR 7.5 Is it important to identify and define all of the methods that a class will contain during the early stages of problem solution design? Discuss.

- SR 7.5 在问题解决设计的早期阶段，识别和定义类将包含的所有方法是否重要？讨论。

![](img/1efaab5d34a978460f04ec9facb45c1a_329_0.png)

## 7.3 Static Class Members

## 7.3 静态类成员

We've used static methods in various situations in previous examples in the book. For example, all the methods of the Math class are static. Recall that a static method is one that is invoked through its class name, instead of through an object of that class.

在本书之前的示例中，我们在各种情况下使用过静态方法。例如，Math 类的所有方法都是静态的。请回顾，静态方法是通过其类名调用的方法，而不是通过该类的对象调用的。

Not only can methods be static, but variables can be static as well. We declare static class members using the static modifier.

不仅方法可以是静态的，变量也可以是静态的。我们使用 static 修饰符声明静态类成员。

![](img/1efaab5d34a978460f04ec9facb45c1a_329_1.png)

Deciding whether to declare a method or variable as static is a key step in class design. Let's examine the implications of static variables and methods more closely.

决定是否将方法或变量声明为静态是类设计的关键步骤。让我们更仔细地研究静态变量和方法的影响。

### Static Variables

### 静态变量

So far, we've seen two categories of variables: local variables that are declared inside a method, and instance variables that are declared in a class but not inside a method. The term instance variable is used, because each instance of the class has its own version of the variable. That is, each object has distinct memory space for each variable so that each object can have a distinct value for that variable.

到目前为止，我们已经看到两类变量：在方法内部声明的局部变量，以及在类中但不在方法内部声明的实例变量。之所以使用实例变量这个术语，是因为类的每个实例都有自己的变量版本。也就是说，每个对象为每个变量都有独立的内存空间，因此每个对象可以为该变量具有不同的值。

### KEY CONCEPT
A static variable is shared among all instances of a class.

### 关键概念
静态变量在类的所有实例之间共享。

A static variable, which is sometimes called a class variable, is shared among all instances of a class. There is only one copy of a static variable for all objects of the class. Therefore, changing the value of a static variable in one object changes it for all of the others. The reserved word static is used as a modifier to declare a static variable as follows:

静态变量（有时称为类变量）在类的所有实例之间共享。类的所有对象只有一个静态变量副本。因此，在一个对象中更改静态变量的值会更改所有其他对象的值。保留字 static 用作修饰符来声明静态变量，如下所示：

```
private static int count = 0;
```

Memory space for a static variable is established when the class that contains it is referenced for the first time in a program. A local variable declared within a method cannot be static.

当包含静态变量的类在程序中首次被引用时，会为其建立内存空间。在方法内部声明的局部变量不能是静态的。

Constants, which are declared using the final modifier, are often declared using the static modifier. Because the value of constants cannot be changed, there might as well be only one copy of the value across all objects of the class.

常量（使用 final 修饰符声明）通常也使用 static 修饰符声明。因为常量的值不能更改，所以类的所有对象中只有一个值的副本就足够了。

### Static Methods

### 静态方法

In Chapter 3 we briefly introduced the concept of a static method (also called a class method). Static methods can be invoked through the class name. We don't have to instantiate an object of the class in order to invoke the method. In Chapter 3 we noted that all the methods of the Math class are static methods. For example, in the following line of code the sqrt method is invoked through the Math class name:

在第 3 章中，我们简要介绍了静态方法（也称为类方法）的概念。静态方法可以通过类名调用。我们不需要实例化类的对象来调用该方法。在第 3 章中，我们指出 Math 类的所有方法都是静态方法。例如，在以下代码行中，sqrt 方法是通过 Math 类名调用的：

```
System.out.println ("Square root of 27: " + Math.sqrt(27));
```

The methods in the Math class perform basic computations based on values passed as parameters. There is no object state to maintain in these situations; therefore, there is no good reason to create an object in order to request these services.

Math 类中的方法根据作为参数传递的值执行基本计算。在这些情况下，没有要维护的对象状态；因此，没有充分的理由创建对象来请求这些服务。

A method is made static by using the static modifier in the method declaration. As we've seen many times, the main method of a Java program must be declared with the static modifier; this is done so that main can be executed by the interpreter without instantiating an object from the class that contains main.

通过在方法声明中使用 static 修饰符来使方法成为静态方法。正如我们多次看到的那样，Java 程序的 main 方法必须声明为 static 修饰符；这样做是为了让解释器在不实例化包含 main 的类的对象的情况下执行 main。

