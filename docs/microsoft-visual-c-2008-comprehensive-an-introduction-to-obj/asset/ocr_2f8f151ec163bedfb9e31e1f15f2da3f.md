Programmers who create or use new derived classes already understand how the base class works, so the time it takes to learn the new class features is reduced. When you create a derived class in C#, the base class source code is not changed. Thus, the base class maintains its integrity.

Classes that are not intended to be instantiated and that contain only static members are declared as static classes. You cannot extend static classes. For example, System.Console is a static class.

When you think about classes, you need to think about the commonalities between them, and then you can create base classes from which to inherit. You might even be rewarded professionally when you see your own superclasses extended by others in the future.

# TWO TRUTHS AND A LIE: RECAPPING THE BENEFITS OF USING INHERITANCE

+   1. Inheritance enables you to create powerful computer programs more easily.
+   2. Without inheritance, you could create every part of a program from scratch, but reusing existing classes and interfaces makes your job easier.
+   3. Inheritance is frequently inefficient because base class code is seldom reliable when extended to a derived class.

# YOU DO IT

In this section, you will create a working example of inheritance. You will create this example in four parts:

+   1. You will create a general BankLoan class that holds data pertaining to a bank loan—a loan number, a customer name, and the amount borrowed.
+   2. After you create the general BankLoan class, you will write a program to instantiate and use a BankLoan object.
+   3. You will create a more specific CarLoan derived class that inherits the attributes of the BankLoan class but adds information about the automobile that serves as collateral for the loan.
+   4. You will modify the BankLoan demonstration program to add a CarLoan object and demonstrate its use.