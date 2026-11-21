When you need to repeatedly use a class from the same namespace, you can shorten the statements you type by using a clause that indicates a namespace where the class can be found. You use a namespace with a using clause, or using directive, as shown in the shaded statement in the program in Figure 1-7. If you type using System; prior to the class definition, the compiler knows to use the System namespace when it encounters the Console class. The output of the program in Figure 1-7 is identical to that in Figure 1-5, in which System and Out were both repeated with each WriteLine() statement.

![](bbox=[0.203, 0.256, 0.655, 0.432])

Figure 1-7 A program that produces three lines of output with a using System clause and no explicit reference to the Out object

# NOT RECOMMENDED: USING AN ALIAS

At this point, the clever programmer will say, “I’ll shorten my typing tasks even further by typing using System.Console; at the top of my programs, and producing output with statements like WriteLine(“Hi”);.” However, using cannot be used with a class name like System.Console—only with a namespace name like System. Another option is to assign an alias to a class with a using clause. An alias is an alternative name for a class. You might assign one as a convenience when a fully qualified class name is very long. For example, Figure 1-8 shows a program that uses an alias for System.Console (see shaded statement). The lines of code within the program are shorter, but more difficult for another programmer to read. In general, and especially while you are learning C#, you should avoid using aliases if your intention is simply to reduce typing.

![](bbox=[0.203, 0.713, 0.863, 0.903])

Figure 1-8 Using an alias for System.Console-a technique that is not recommended