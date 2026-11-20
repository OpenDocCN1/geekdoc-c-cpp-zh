All is well with the first two entries, but the third one has an embarrassing arithmetic error: 70 plus 3 is not 74.

# Listing 6-2: Bad Tax!

```
import java.text.*;
import java.util.*;

public class BadTax
{
   static Scanner sc = new Scanner(System.in);
   static NumberFormat cf =
      NumberFormat.getCurrencyInstance();

   public static void main(String[] args)
   {
      double subTotal, salesTax, invoiceTotal;
      double taxRate = 0.05;

      System.out.printIn(
         "Welcome to the sales tax calculator.");
      do
      {
         System.out.print("\nEnter subtotal: ");
         subTotal = sc.nextDouble();
         sc.nextLine();

         salesTax = subTotal * taxRate;
         invoiceTotal = subTotal + salesTax;

         System.out.print("Subtotal: ");
         System.out.printIn(cf.format(subTotal));
         System.out.print("Sales tax: ");
         System.out.printIn(cf.format(salesTax));
         System.out.print("Invoice total: ");
         System.out.printIn(cf.format(invoiceTotal));
      } while (getAnother());
   }

   static boolean getAnother()
   {
      System.out.print("\nAgain? (Y or N) ");
      if (sc.nextLine().equalsIgnoreCase("Y"))
         return true;
      else
         return false;
   }
}
```

The moral of the story is that you should _never_ use double to represent decimal values in any application that needs decimal arithmetic to be accurate. That caveat includes most applications that have anything to do with money. You don't want to send a customer an inaccurate invoice, do you?