
## CHAPTER 13 Introduction to Classes

| 13.1 | Procedural and Object-Oriented Programming | 13.12 | Arrays of Objects |
| --- | --- | --- | --- |
| 13.2 | Introduction to Classes | 13.13 | Focus on Problem Solving and Program Design: An OOP Case Study |
| 13.3 | Defining an Instance of a Class | 13.14 | Focus on Object-Oriented Programming: Creating an Abstract Array Data Type |
| 13.4 | Why Have Private Members? | 13.15 | Focus on Object-Oriented Design: The Unified Modeling Language (UML) |
| 13.5 | Focus on Software Engineering: Separating Class Specification from Implementation | 13.16 | Focus on Object-Oriented Design: Finding the Classes and Their Responsibilities |
| 13.6 | Inline Member Functions | | |
| 13.7 | Constructors | | |
| 13.8 | Passing Arguments to Constructors | | |
| 13.9 | Destructors | | |
| 13.10 | Overloading Constructors | | |
| 13.11 | Private Member Functions | | |

### 13.1 Procedural and Object-Oriented Programming

**CONCEPT:** Procedural programming is a method of writing software. It is a programming practice centered on the procedures or actions that take place in a program. Object-oriented programming is centered around the object. Objects are created from abstract data types that encapsulate data and functions together.

There are two common programming methods in practice today: procedural programming and object-oriented programming (or OOP). Up to this chapter, you have learned to write procedural programs.

In a procedural program, you typically have data stored in a collection of variables and/or structures, coupled with a set of functions that perform operations on the data. The data and the functions are separate entities. For example, in a program that works with the geometry of a rectangle you might have the variables in Table 13-1:

Table 13-1

| Variable Definition | Description |
|---|---|
| `double width;` | Holds the rectangle's width |
| `double length;` | Holds the rectangle's length |

In addition to the variables listed in Table 13-1, you might also have the functions listed in Table 13-2:

Table 13-2

| Function Name | Description |
|---|---|
| `setData()` | Stores values in width and length |
| `displayWidth()` | Displays the rectangle's width |
| `displayLength()` | Displays the rectangle's length |
| `displayArea()` | Displays the rectangle's area |

Usually the variables and data structures in a procedural program are passed to the functions that perform the desired operations. As you might imagine, the focus of procedural programming is on creating the functions that operate on the program's data.

Procedural programming has worked well for software developers for many years. However, as programs become larger and more complex, the separation of a program's data and the code that operates on the data can lead to problems. For example, the data in a procedural program are stored in variables, as well as more complex structures that are created from variables. The procedures that operate on the data must be designed with those variables and data structures in mind. But, what happens if the format of the data is altered? Quite often, a program's specifications change, resulting in redesigned data structures. When the structure of the data changes, the code that operates on the data must also change to accept the new format. This results in additional work for programmers and a greater opportunity for bugs to appear in the code.

This problem has helped influence the shift from procedural programming to object-oriented programming (OOP). Whereas procedural programming is centered on creating procedures or functions, object-oriented programming is centered on creating objects. An object is a software entity that contains both data and procedures. The data that are contained in an object are known as the object's attributes. The procedures that an object performs are called member functions. The object is, conceptually, a self-contained unit consisting of attributes (data) and procedures (functions). This is illustrated in Figure 13-1.

OOP addresses the problems that can result from the separation of code and data through encapsulation and data hiding. Encapsulation refers to the combining of data and code into a single object. Data hiding refers to an object's ability to hide its data from code that is outside the object. Only the object's member functions may directly access and make changes to the object's data. An object typically hides its data, but allows outside code to access its member functions. As shown in Figure 13-2, the object's member functions provide programming statements outside the object with indirect access to the object's data.

Figure 13-1

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_732_0.png)

NOTE: In other programming languages, the procedures that an object performs are often called methods.

Figure 13-2

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_732_1.png)

When an object's internal data are hidden from outside code, and access to that data is restricted to the object's member functions, the data are protected from accidental corruption. In addition, the programming code outside the object does not need to know about the format or internal structure of the object's data. The code only needs to interact with the object's functions. When a programmer changes the structure of an object's internal data, he or she also modifies the object's member functions so they may properly operate on the data. The way in which outside code interacts with the member functions, however, does not change.

An everyday example of object-oriented technology is the automobile. It has a rather simple interface that consists of an ignition switch, steering wheel, gas pedal, brake pedal, and a gear shift. Vehicles with manual transmissions also provide a clutch pedal. If you want to drive an automobile (to become its user), you only have to learn to operate these elements of its interface. To start the motor, you simply turn the key in the ignition switch. What happens internally is irrelevant to the user. If you want to steer the auto to the left, you rotate the steering wheel left. The movements of all the linkages connecting the steering wheel to the front tires occur transparently.

Because automobiles have simple user interfaces, they can be driven by people who have no mechanical knowledge. This is good for the makers of automobiles because it means more people are likely to become customers. It's good for the users of automobiles because they can learn just a few simple procedures and operate almost any vehicle.

These are also valid concerns in software development. A real-world program is rarely written by only one person. Even the programs you have created so far weren't written entirely by you. If you incorporated C++ library functions, or objects like cin and cout, you used code written by someone else. In the world of professional software development, programmers commonly work in teams, buy and sell their code, and collaborate on projects. With OOP, programmers can create objects with powerful engines tucked away “under the hood,” protected by simple interfaces that safeguard the object's algorithms.

### Object Reusability

In addition to solving the problems of code/data separation, the use of OOP has also been encouraged by the trend of object reusability. An object is not a stand-alone program, but is used by programs that need its service. For example, Sharon is a programmer who has developed an object for rendering 3D images. She is a math whiz and knows a lot about computer graphics, so her object is coded to perform all the necessary 3D mathematical operations and handle the computer's video hardware. Tom, who is writing a program for an architectural firm, needs his application to display 3D images of buildings. Because he is working under a tight deadline and does not possess a great deal of knowledge about computer graphics, he can use Sharon's object to perform the 3D rendering (for a small fee, of course!).

### Classes and Objects

Now let's discuss how objects are created in software. Before an object can be created, it must be designed by a programmer. The programmer determines the attributes and functions that are necessary, and then creates a class. A class is code that specifies the attributes
