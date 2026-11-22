# 01 OOP Fundamentals

# OBJECTIVES

+   - Understand about the object-oriented programming(OOP) concepts
+   - Explore the public, private, and protected members
+   - Learn about the concept of inheritance and derive classes
+   - Study about the single and multiple inheritance

Previously, C was an extremely popular language among programmers, and it seemed that C was the perfect programming language combining the best elements of low-level language and higher-level languages into a programming language. However, C had its limitations; for example, when C programs grew longer, they became more unwieldy, because programmers could not reduce long C program into self-contained compartments. This meant that the code in the first line of a long program could interfere with the code in the last line, and the programmer had to keep the whole code in mind while programming. Then, the concept of OOP was introduced to cut long programs into manageable semi-automatic units called classes. With the introduction of OOP several programming languages, such as C++ and Java, were emerged that support OOP. OOP is a programming paradigm that allows a programmer to map the real world entities, such as car, employee, and student, with the objects. This chapter discusses OOP concepts in detail that allows you to properly correlate the real world problems with the classes and objects or OOP. Then, you explore how the accessibility of the members of a class is controlled using the access specifiers, namely public, private, protected, and default. The concept of inheritance is explained in detail in this chapter that allows you to reuse the code already written in the existing classes, which in turn reduces your time and effort of coding classes. Lastly, you will learn about the types of inheritance to properly understand the concept of inheritance.

# 1.1 Introducing OOP

OOP is a technique that allows you to implement the famous programming dictum: divide and conquer . The idea behind OOP is to encapsulate private data and methods into objects, thereby making each object semi-autonomous.

The concept of OOP can be understood better with the help of a scenario. Imagine you have placed several pipes, pumps, a compressor, and all kinds of switches in your kitchen to keep food cool. Every time the temperature of the food gets too high, you turn on the compressor, open the valves, and start cranking the pumps manually. Now, suppose you wrap all these functionalities into an object, say, a refrigerator, in which all these operations are handled automatically inside the object with proper coordination between the various parts. This is the concept behind encapsulation; or in other words, encapsulation hides the complexity of a class by providing an object of a class. The object handles all the work internally and can be easily