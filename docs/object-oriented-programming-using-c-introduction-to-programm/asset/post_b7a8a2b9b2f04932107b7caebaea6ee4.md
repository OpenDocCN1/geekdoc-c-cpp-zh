
## PROCEDURAL PROGRAMMING

For most of the history of computer programming, which now covers roughly 60 years, most programs were written procedurally. **Procedural programs** consist of a series of steps or procedures that take place one after the other. The programmer determines the exact conditions under which a procedure takes place, how often it takes place, and when the program stops.

Programmers write procedural programs in many programming languages, such as COBOL, BASIC, FORTRAN, and RPG. You can also write procedural programs in C++. Although each language has a different syntax, they all share many elements.

Over the years, as programmers have sought better ways to accommodate the way people work best on computers, procedural programming techniques have evolved into object-oriented techniques. Some older languages do not support object-oriented techniques, but several newer languages do, including Visual Basic, Java, C#, and C++.

## EARLY PROCEDURAL PROGRAMS

When programming languages were first used, the programmer's job was to break a task into small, specific steps. Each step was then coded in an appropriate language.

Consider a program that creates customer bills for a small business. Assume that the business sells only one product that costs exactly $7.99. Each customer order must contain the desired quantity of the item and the customer's name and address. If you could write the program in English rather than in a programming language, a simple version of the program might look something like Figure 1-1.

```
declare variables quantityOrdered, customerName, customerAddress, and balanceDue
read in quantityOrdered, customerName, and customerAddress from disk
print "From:"
print "ABC Company"
print "Stevens Point, WI"
print "Send To:"
print customerName
print customerAddress
multiply quantityOrdered by 7.99 giving balanceDue
print balanceDue
```

Figure 1-1 English language version of a simple procedural billing program

The programmer creates every step needed to produce a bill. He or she also chooses unique, descriptive variable names, such as `customerName` and `balanceDue`.

> 3D In a real-life program used by a business, often called a **production program**, the data stored in variables such as `customerName` and `customerAddress` would be divided into separate fields, such as first name, last name, street address, city, state, and zip code are likely to be separate variables. The example in Figure 1-1 uses `customerName` and `customerAddress` to limit the number of statements.

Basic logic components used in programs are called **control structures**. Three basic control structures are used in procedural programming. In the **sequence structure**, program steps execute one after another, without interruption. The order of some of the statements is important; for example, when producing a bill, you must determine the balanceDue before you can print it out. For some other statements, however, order is unimportant. In the process shown in Figure 1-1, you can print the “From:” and “Send To:” information, compute the balanceDue, and then print the balanceDue, but you can instead compute the balanceDue first, print the “From:” and “Send To:” information, and then print the balanceDue with no difference in the resulting bill.

Programmers also can call a selection structure an if-then or an if-then-else.

Procedural programs can also include a second control structure called a **selection structure**, which you use to perform different tasks based on a condition. Perhaps you give $5 discount to any customer who orders more than a dozen of an item. Figure 1-2 shows how this is accomplished. The selection occurs in the second statement from the bottom of the program.

```
declare variables quantityOrdered, customerName, customerAddress, and balanceDue
read in quantityOrdered, customerName, and customerAddress from disk
print "From:"
print "ABC Company"
print "Stevens Point, WI"
print "Send To:"
print customerName
print customerAddress
print
multiply quantityOrdered by 7.99 giving balanceDue
if quantityOrdered is greater than 12 then
subtract 5 from balanceDue
print balanceDue
```

Figure 1-2 Adding a selection structure to the simple procedural billing program

In the example shown in Figure 1-2, $5 is deducted from the balanceDue if—and only if—the customer orders more than 12 items. The actual program that produces bills for a company might have many more selection statements than this example and is usually far more detailed. What if you’re out of stock? What about taxes? What if the customer has a credit balance that should be applied to this order? What if one of the data items like quantityOrdered or customerAddress has been left blank? Some programs contain dozens or even hundreds of selection statements.

The third control structure used in computer programs is the **loop structure**, which repeats actions while some condition remains unchanged. When companies bill customers, they usually bill many customers at one time. The relevant program accesses a customer record from an input file, produces a bill, and continues to repeat the same steps until no more customers remain in the file. The example in Figure 1-3 shows a program that loops.

```
declare variables quantityOrdered, customerName, customerAddress, and balanceDue
repeat until there are no more input records on the disk
read in quantityOrdered, customerName, and customerAddress from disk
print "From:"
print "ABC Company"
print "Stevens Point, WI"
print "Send To:"
print customerName
print customerAddress
multiply quantityOrdered by 7.99 giving balanceDue
if quantityOrdered is greater than 12 then
subtract 5 from balanceDue
print balanceDue
```

Figure 1-3 Adding a loop to a simple procedural billing program

The indentation shown in the code in Figure 1-3 indicates that all 10 statements, from “read” until “print balanceDue”, occur repeatedly “until there are no more input records on the disk”.

> Some programmers call the loop structure a repetition or iteration structure.

> In reality, production programmers structure their loops a little differently to avoid printing one useless customer bill after the last data record is read from the disk. You will become comfortable with this concept after you learn about writing C++ loops.

The billing program shown in Figure 1-3 does not contain nearly as many sequential steps, selections, or loops as a full-blown production program would, but even as it stands, the billing program contains quite a few statements. As programs grow more complicated, they can contain many hundreds or even thousands of separate statements, and are difficult to follow. Luckily, all modern programming languages allow programmers to break their programs into smaller, easier-to-follow modules.

## MODULARITY AND ABSTRACTION

Programming in the oldest procedural languages had two major disadvantages:

- The programming process involved so much detail that the programmer (and any person reading the program) lost sight of the big picture.

- Similar statements required in various parts of the program had to be rewritten in more than one place.

Writing programs became easier when programming languages began to allow the programmer to write methods—groups of statements that can be executed as a unit. Using methods allows programmers to group statements together into modules, which are known in various programming languages as functions, procedures, methods, subprograms, subroutines, or simply routines. For example, you can create a module named printReturnAddress(), as shown in the sample code in Figure 1-4. The module name printReturnAddress() is followed by a set of empty parentheses for two reasons:

- Using the parentheses helps you identify printReturnAddress() as a module rather than a variable or other program component.

- You will learn shortly that in C++ (as well as in many other programming languages), parentheses are used when naming all modules.

In general, C++ programmers use the term "modules" when referring to methods. You will learn more generic term. You will learn more about functions later in this chapter.

![](img/931ae0131a3043a96531f0f62c6ccd8c_31_0.png)

You can then change the customer billing program so it looks like the sample code in Figure 1-5. The shaded statement executes the entire printReturnAddress() module that performs the three actions listed in Figure 1-4.

![](img/931ae0131a3043a96531f0f62c6ccd8c_31_1.png)

The program that includes the printReturnAddress() module is slightly shorter than the original program because three separate statements are summarized by a single module name. The use of the method name in the program represents a call to the method—using the method's name to cause execution of the statements within the method.

Modular programs are easier to read than nonmodular ones, because one descriptive group name represents an entire series of detailed steps. If more modules are created, the main program can
