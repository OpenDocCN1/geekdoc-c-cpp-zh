+   5. Add a statement that prints column headings under which you can list combinations of call lengths, rates, and prices. The three column headings are right-aligned, each in a field 10 characters wide.
+   Console.WriteLine("{0, 10}{1, 10}{2, 10}",
+   "Minutes", "Rate", "Price");

+   6. Add a pair of nested loops that, in turn, passes each callLength and each rate to the CalcPhoneCallPrice() method. As each pair is passed, the result is stored in the priceOfCall variable, and the details are displayed. Using the nested loops allows you to pass each combination of call time and rate so that multiple possibilities for the values can be tested conveniently.
+   for(int x = 0; x < callLength.Length; ++x)
+   {
+       for(int y = 0; y < rate.Length; ++y)
+       {
+           priceOfCall = CalcPhoneCallPrice(callLength[x],
+           rate[y]);
+           Console.WriteLine("{0, 10}{1, 10}{2, 10}",
+           callLength[x], rate[y],
+           priceOfCall.ToString("C"));
+       }
+   }

+   7. Add a closing curly brace for the Main() method and another for the PhoneCall class.

+   8. Save the file as PhoneCall.cs. Compile and run the program. The output looks like Figure 6-37. It shows how a single method can produce a variety of results when you use different values for the arguments.

![](bbox=[0.04, 0.56, 0.38, 0.72])

Figure 6-37 Output of the PhoneCall program

# USING REFERENCE PARAMETERS

You use reference parameters when you want a method to have access to the memory address of arguments in a calling method. For example, suppose you have two values and you want to exchange them (or swap them), making each equal to the value of the other. Because you want to change two values, a method that accepts copies of arguments will not work—a method can return, at most, one value. Therefore, you can use reference parameters to provide your method with the actual addresses of the values you want to change.