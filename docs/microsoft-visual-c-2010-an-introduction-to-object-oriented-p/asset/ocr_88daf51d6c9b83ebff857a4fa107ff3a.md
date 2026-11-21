# # Continuing to Learn about Controls and Events

If you examine the Visual Studio IDE, you will discover many additional Controls that contain hundreds of properties and events. No single book or programming course can demonstrate all of them for you. However, if you understand good programming principles and the syntax and structure of C# programs, learning about each new C# feature becomes progressively easier. When you encounter a new control in the IDE, you probably can use it without understanding all the code generated in the background, but when you do understand the background, your knowledge of C# is more complete.

Continue to explore the Help facility in the Visual Studio IDE. Particularly, read the brief tutorials there. Also, you should search the Internet for C# discussion groups. C# is a new, dynamic language, and programmers pose many questions to each other online. Reading these discussions can provide you with valuable information and suggest new approaches to resolving problems.

# ## You Do It

# ### Creating Delegates

To demonstrate how delegates work, you will create two delegate instances in the next steps and assign different method references to them.

To demonstrate delegates:

+   1. Open a new file in your text editor. Type the necessary using statement, then create a delegate that encapsulates a void method that accepts a double argument:
+   
+      using System;
+      delegate void DiscountDelegate(ref double saleAmount);
+   
+   2. Begin creating a Discount class that contains a StandardDiscount() method. The method accepts a reference parameter that represents an amount of a sale. If the sale amount is at least $1000.00, a discount of 5% is calculated and subtracted from the sale amount. If the sale amount is not at least $1000, nothing is subtracted.