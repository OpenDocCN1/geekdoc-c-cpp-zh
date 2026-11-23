
Write a program that reads the posted voting list from a file and outputs the percent of votes cast for each ballot item. You may assume that the file does not have any header lines. The first line will contain a voter ID and a string representing votes. Define a class named Voter that stores an individual’s voting record. The class should have a constructor that takes as input a string of votes (for example, "CDGH"), a voter ID, and accessor function(s) that return the person’s ID or vote for a specific question. Store each Voter instance in an array or vector. Your program should iterate over the array to compute and output the percent of votes cast for each candidate, proposition, and measure. It should then prompt the user to enter a voter ID, iterate over the list again to find the object with that ID, and print his or her votes.

- 13. Create a class called StudentRecord. The class should store a student’s first name, second name, and the course. The class should store the student’s scores as an array of four subjects taken by the student. Create appropriate constructors, accessor and manipulator for the class. The class should have a method get_average for calculating the average, and printing that the student has failed if the average score is less than 50, or passed if the score is more. It should then return the student’s average score for all four subjects. Test the class by creating a Student object and test its methods. Loop through the array of four elements to enter the student’s scores before printing his or her average.

- 14. Create a class named PatientRecord. The class is supposed to store a record of all patients visiting a hospital. The class should store a patient’s full name, date of birth, gender, name of the physician attending the patient, and the patient’s file number. The class should include appropriate functions to access or change the patient records along with a constructor. Make an array or vector of Patient objects to store all records from a text file. The program aims to convert all past records that are stored in electronic flat files to this structured form, for easy processing. The patient records should come from a separate text file. Listed below is a sample file:

```
Janeth James,12/07/1987,Doctor Happy Christopher,File:0412.
```

## Separate Compilation and Namespaces 12

- 12.1 SEPARATE COMPILATION 734
- ADTs Reviewed 735
- Case Study: DigitalTime—A Class Compiled Separately 736
- Using #ifndef 745
- Programming Tip: Defining Other Libraries 748
- 12.2 NAMESPACES 749
- Namespaces and using Directives 749
- Creating a Namespace 751
- Qualifying Names 754
- A Subtle Point About Namespaces (Optional) 755
- Unnamed Namespaces 756
- Programming Tip: Choosing a Name for a Namespace 761
- Pitfall: Confusing the Global Namespace and the Unnamed Namespace 762

> > From mine own library with volumes that
> > I prize above my dukedom.
> >
> > WILLIAM SHAKESPEARE, The Tempest

## INTRODUCTION

This chapter covers two topics that have to do with how you organize a C++ program into separate parts. Section 12.1 on separate compilation discusses how a C++ program can be distributed across a number of files so that when some parts of the program change, only those parts need to be recompiled. The separate parts can also be more easily reused in other applications.

Section 12.2 discusses namespaces, which we introduced briefly in Chapter 2. Namespaces are a way of allowing us to reuse the names of classes, functions, and other items by qualifying the names to indicate different uses. Namespaces divide your code into sections so that the different sections may reuse the same names with differing meanings. Namespaces allow a kind of local meaning for names that is more general than local variables.

## PREREQUISITES

This chapter uses material from Chapters 2 through 6 and 10 through 11.

## 12.1 SEPARATE COMPILATION

> > Your "if" is the only peacemaker; much virtue in "if."
> >
> > WILLIAM SHAKESPEARE, As You Like It

C++ has facilities for dividing a program into parts that are kept in separate files, compiled separately, and then linked together when (or just before) the program is run. You can place the definition for a class (and its associated function definitions) in files that are separate from the programs that use the class. That way you can build up a library of classes so that many programs can use the same class. You can compile the class once and then use it in many different programs, just like you use the predefined libraries (such as those with header files iostream and cstdlib). Moreover, you can define the class itself in two files so that the specification of what the class does is separate from how the class is implemented. If your class is defined following the guidelines we have been given you and you change only the implementation of the class, then you need only recompile the file with the class implementation. The other files, including the files with the programs that use the class, need not be changed or even recompiled. In this section, we tell you how to carry out this separate compilation of classes.

### ADTs Reviewed

Recall that an ADT (abstract data type) is a class that has been defined so as to separate the interface and the implementation of the class. All your class definitions should be ADTs. In order to define a class so that it is an ADT, you need to separate the specification of how the class is used by a programmer from the details of how the class is implemented. The separation should be so complete that you can change the implementation without needing to change any program that uses the class in any way. The way to ensure this separation can be summarized in three rules:

- 1. Make all the member variables private members of the class.

- 2. Make each of the basic operations for the ADT (the class) either a public member function of the class, a friend function, an ordinary function, or an overloaded operator. Group the class definition and the function and operator declarations together. This group, along with its accompanying comments, is called the interface for the ADT. Fully specify how to use each such function or operator in a comment given with the class or with the function or operator declaration.

- 3. Make the implementation of the basic operations unavailable to the programmer who uses the abstract data type. The implementation consists of the function definitions and overloaded operator definitions (along with any helping functions or other additional items these definitions require).

In C++, the best way to ensure that you follow these rules is to place the interface and the implementation of the ADT class in separate files. As you might guess, the file that contains the interface is often called the interface file, and the file that contains the implementation is called the implementation file. The exact details of how to set up, compile, and use these files will vary slightly from one version of C++ to another, but the basic scheme is the same in all versions of C++. In particular, the details of what goes into the files are the same in all systems. The only things that vary are what commands you use to compile and link these files. The details about what goes into these files are illustrated in the next Case Study.

An ADT class has private member variables. Private member variables (and private member functions) present a problem to our basic philosophy of placing the interface and the implementation of an ADT in separate files. The public part of the class definition for an ADT is part of the interface for the ADT, but the private part is part of the implementation. This is a problem because C++ will not allow you to split the class definition across two files. Thus, some sort of compromise is needed. The only sensible compromise, and the one we use, is to place the entire class definition in the interface file. Since a programmer who is using the ADT class cannot use any of the private members of the class, the private members will, in effect, still be hidden from the programmer.

> Private members are part of the implementation.
