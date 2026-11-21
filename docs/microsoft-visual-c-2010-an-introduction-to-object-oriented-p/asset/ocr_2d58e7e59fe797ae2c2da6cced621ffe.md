```
public static double CalcPhoneCallPrice(int minutes,
    double rate)
{
    const double BASE_FEE = 0.25;
    double callFee;
    callFee = BASE_FEE + minutes * rate;
    return callFee;
}
```

+   4. Add the Main() method header for the PhoneCall class.
+   Begin the method by declaring two arrays; one contains two
+   call lengths and the other contains two rates. You will use
+   all the possible combinations of call lengths and rates to test
+   the CalcPhoneCallPrice() method. Also, declare a double
+   named priceOfCall that will hold the result of a calculated
+   call price.
+   
+   public static void Main()
+   {
+       int[] callLength = {2, 5};
+       double[] rate = { 0.03, 0.12};
+       double priceOfCall;
+   }

+   5. Add a statement that displays column headings under which
+   you can list combinations of call lengths, rates, and prices.
+   The three column headings are right-aligned, each in a field
+   ten characters wide.
+   
+   Console.WriteLine("{0, 10}{1, 10}{2, 10}",
+       "Minutes", "Rate", "Price");

+   6. Add a pair of nested loops that, in turn, passes each
+   callLength and each rate to the CalcPhoneCallPrice()
+   method. As each pair is passed, the result is stored in the
+   priceOfCall variable, and the details are displayed. Using the
+   nested loops allows you to pass each combination of call time
+   and rate so that multiple possibilities for the values can be
+   tested conveniently.
+   
+   for(int x = 0; x < callLength.Length; ++x)
+       for(int y = 0; y < rate.Length; ++y)
+       {
+           priceOfCall = CalcPhoneCallPrice(callLength[x],
+               rate[y]);
+           Console.WriteLine("{0, 10}{1, 10}{2, 10}",
+               callLength[x], rate[y],
+               priceOfCall.ToString("C"));
+       }

+   7. Add a closing curly brace for the Main() method and another
+   for the PhoneCall class.