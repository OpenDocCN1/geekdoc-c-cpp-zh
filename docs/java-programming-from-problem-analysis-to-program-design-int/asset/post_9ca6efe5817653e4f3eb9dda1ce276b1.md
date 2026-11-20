
The heading of the default constructor is:
public Clock()

The heading of the constructor with parameters is:
public Clock(int hours, int minutes, int seconds)

The definition of the class Clock has 16 members: 11 methods to implement the 11 operations, 2 constructors, and 3 instance variables to store the hours, minutes, and seconds.

> NOTE If you do not include any constructor in a class, then Java automatically provides the default constructor. Therefore, when you create an object, the instance variables are initialized to their default values. For example, int variables are initialized to 0. If you provide at least one constructor and do not include the default constructor, then Java will not automatically provide the default constructor. Generally, if a class includes constructors, you should also include the default constructor.

## Unified Modeling Language Class Diagrams

A class and its members can be described graphically using Unified Modeling Language (UML) notation. For example, Figure 8-1 shows the UML diagram of the class Clock. Also, what appears in the figure is called the UML class diagram of the class.

![](img/385f0ac1812333f7bf8ea10e955cbe13_509_0.png)

FIGURE 8-1 UML class diagram of the class Clock

The top box in the UML diagram contains the name of the class. The middle box contains the data members and their data types. The last box contains the method names, parameter list, and return types. The + (plus) sign in front of a member indicates that it is a public member; the – (minus) sign indicates that it is a private member. The # symbol before a member name indicates that it is a protected member.

## Variable Declaration and Object Instantiation

Once a class is defined, you can declare reference variables of that class type. For example, the following statements declare myClock and yourClock to be reference variables of type Clock:

```
Clock myClock;       //Line 1
Clock yourClock;     //Line 2
```

These statements do not allocate memory spaces to store the hours, minutes, and seconds. Next, we explain how to allocate memory space to store the hours, minutes, and seconds, and how to access memory space using the variables myClock and yourClock.

The class Clock has three instance variables. To store the hours, minutes, and seconds, we need to create a Clock object, which is accomplished by using the operator new.

The general syntax for using the operator new is:

```
new className()       //Line 3
```

or:

```
new className(argument1, argument2, ..., argumentN)   //Line 4
```

The expression in Line 3 instantiates the object and initializes the instance variables of the object using the default constructor. The expression in Line 4 instantiates the object and initializes the instance variables using a constructor with parameters.

For the expression in Line 4:

- The number of arguments and their type should match the formal parameters (in the order given) of one of the constructors.
- If the type of the arguments does not match the formal parameters of any constructor (in the order given), Java uses type conversion and looks for the best match. For example, an integer value might be converted to a floating-point value with a zero decimal part. Any ambiguity will result in a compile-time error.

Consider the following statements (notice that myClock and yourClock are as declared in Lines 1 and 2):

```
myClock = new Clock();       //Line 5
yourClock = new Clock(9, 35, 15);   //Line 6
```

The statement in Line 5 allocates memory space for a Clock object, initializes each instance variable of the object to 0, and stores the address of the object into myClock. The statement in Line 6 allocates memory space for a Clock object; initializes the instance variables hr, min, and sec of the object to 9, 35, and 15, respectively; and stores the address of the object into yourClock (see Figure 8-2).

![](img/385f0ac1812333f7bf8ea10e955cbe13_511_0.png)

FIGURE 8-2 Variables myClock and yourClock and associated Clock objects

To be specific, we call the object to which myClock points the object myClock and the object to which yourClock points the object yourClock (see Figure 8-3).

![](img/385f0ac1812333f7bf8ea10e955cbe13_511_1.png)

FIGURE 8-3 Objects myClock and yourClock

Of course, you can combine the statements to declare the variable and instantiate the object into one statement. For example, the statements in Lines 1 and 5 can be combined as:

```
Clock myClock = new Clock(); //declare and instantiate myClock
```

That is, the preceding statement declares myClock to be a reference variable of type Clock and instantiates the object myClock to store the hours, minutes, and seconds. Each instance variable of the object myClock is initialized to 0 by the default constructor.

Similarly, the statements in Lines 2 and 6 can be combined as:

```
Clock yourClock = new Clock(9, 35, 15); //declare and //instantiate yourClock
```

That is, the preceding statement declares yourClock to be a reference variable of type Clock and instantiates the object yourClock to store the hours, minutes, and seconds. The instance variables hr, min, and sec of the object yourClock are initialized to 9, 35, and 15, respectively, by the constructor with parameters.

> When we use phrases such as “create an instance of a class type” we mean to: (i) declare a reference variable of the class type, (ii) instantiate the class object, and (iii) store the address of the object into the reference variable declared. For example, the following statements create the object tempClock of the Clock type:
> Clock tempClock = new Clock();
> The object tempClock is accessed via the reference variable tempClock.

Recall from Chapter 3 that a class object is called an instance of that class.

## Accessing Class Members

Once an object of a class is created, the object can access the members (as explained in the next paragraph, after the syntax) of the class. The general syntax for an object to access a data member or a method is:

```
referenceVariableName.memberName
```

The class members that the class object can access depend on where the object is created.

- If the object is created in the definition of a method of the class, then the object can access both the public and private members. We will elaborate on this when we write the definitions of the methods equals, makeCopy, and getCopy of the class Clock later in this chapter.
- If the object is created elsewhere (for example, in a user’s program), then the object can access only the public members of the class.

Recall that in Java, the dot (period) is called the member access operator.

Example 8-1 illustrates how to access the members of a class.

### EXAMPLE 8-1

Suppose that the objects myClock and yourClock have been created as before. Consider the following statements:

```
myClock.setTime(5, 2, 30);
myClock.printTime();
yourClock.setTime(x, y, z); //Assume x, y, and z are variables
//of type int that have been
//initialized.
```

```
if (myClock.equals(yourClock))
.
.
.
```

These statements are legal; that is, they are syntactically correct. Note the following:

- In the first statement, myClock.setTime(5, 2, 30);, the method setTime is executed. The values 5, 2, and 30 are passed as parameters to the method setTime, and the method uses these values to set the values of hr, min, and sec of the object myClock to 5, 2, and 30, respectively.
- Similarly, the second statement executes the method printTime and outputs the values of hr, min, and sec of the object myClock.
- In the third statement, the values of the variables x, y, and z are used to set the values of hr, min, and sec of the object yourClock.
- In the fourth statement, the method equals executes and compares the instance variables of the object myClock with the corresponding instance variables of the object yourClock. Because in this statement the method equals is invoked by the variable myClock, it has direct access to the instance variables of the object myClock. So it needs one more object to compare, which, in this case, is the object yourClock. This explains why the method equals has only one parameter.

The objects myClock and yourClock can access only public members of the class. The following statements are illegal because hr and min are private members of the class Clock and, therefore, cannot be accessed by myClock and yourClock:

```
myClock.hr = 10; //illegal
myClock.min = yourClock.min; //illegal
```

## Built-in Operations on Classes

Most of Java's built-in operations do not apply to classes. You cannot perform arithmetic operations on class objects. For example, you cannot use the operator + to add the values of two Clock objects. Also, you cannot use relational operators to compare two class objects in any meaningful way.

The built-in operator that is valid for classes is the dot operator (.). A reference variable uses the dot operator to access public members; classes can use the dot operator to access public static members.

## Assignment Operator and Classes: A Precaution

This section discusses how the assignment operator works with reference variables and objects.
