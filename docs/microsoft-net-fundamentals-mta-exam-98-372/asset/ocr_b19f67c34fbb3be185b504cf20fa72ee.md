The Orders.dll file contains the Orders assembly, which contains the code for the CompanyA.Orders.OrderValidation class. In the next exercise, you'll write an application that calls a method from this class library.

# REFERENCE A CLASS LIBRARY

GET READY. To write an application that calls a method from this class library, perform the following steps.

+   1. Add a new project based on the Console Application template. Name the project as OrderEntry.

+   2. Click Project > Add Reference. In the Add Reference dialog box, click the Projects tab and then select the Orders project as shown in Figure 1-1. Note that this works only if the two projects are in the same Visual Studio solution. Otherwise, you'll need to browse for the Orders.dll to add the reference.

Figure 1-1 Selecting the Orders project

![](bbox=[0.275, 0.316, 0.953, 0.655])

+   3. Replace the code for the Program.cs file with the following:

```
using System;
using CompanyA.Orders;

namespace CompanyA.OrderEntry
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter a Product Id: ");
            string id = Console.ReadLine();
            Console.WriteLine(
```