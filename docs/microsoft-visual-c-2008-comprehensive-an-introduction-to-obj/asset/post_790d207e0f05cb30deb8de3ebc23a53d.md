
example, Figure 12-22 shows a Form that contains three Buttons and a Label. The buttons have been labeled “A,” “B,” and “3.” Suppose you want to display one message when the user clicks a letter button and a different message when the user clicks a number button. In the IDE, you can double-click the first Button and create an associated method such as the following:

```
private void button1_Click(object sender, EventArgs e)
{
    buttonInfoLabel.Text += "You clicked a letter button";
}
```

![](img/eb7f478c8faf5839c481ed4df6f56c8b_581_0.png)

Figure 12-22 Form displayed by TwoButtonsOneEvent program

If you click the second button so its properties are displayed in the IDE’s Properties list, you can click the Events icon to see a list of events associated with the second button. In Figure 12-23, no Click event has been chosen yet, but a list box is available. This list contains all the existing events that have the correct signature to be the event handler for the event. The list shows that the button1_Click() handler can also handle a button2_Click event, so you can select it. When you run the program, clicking either button produces the output shown in Figure 12-24. When you run the program and click the third button, no message is displayed.

> If you run the application in Figure 12-24 and click a letter button, the label changes. If you subsequently click the “3” button, nothing happens because no event has been associated with the third button, so the Label’s Text property remains “You clicked a letter button.” Most likely, you would want to associate an event with the “3” button to modify the Label’s Text to “You clicked a number button.”

![](img/eb7f478c8faf5839c481ed4df6f56c8b_581_1.png)

Figure 12-23 Event properties for button2

![](img/eb7f478c8faf5839c481ed4df6f56c8b_581_2.png)

Figure 12-24 Output of TwoButtonsOneEvent program after either letter button is clicked

**TIP** When two or more Controls generate the same event, many programmers prefer to generalize the event method name. For example, if button1 and button2 call the same method when clicked, it makes sense to name the event method button_Click() instead of Button1_Click().

**NOTE** Perhaps you have shopped online at a site that offers multiple ways to “buy now.” For example, you might choose a good buy by clicking a “Buy now” from a menu, or click a button. If you click a button, a user’s behavior, it makes sense to provide multiple ways to accommodate it.

## CONTINUING TO LEARN ABOUT CONTROLS AND EVENTS

If you examine the Visual Studio IDE, you will discover many additional Controls that contain hundreds of properties and events. No single book or programming course can demonstrate all of them for you. However, if you understand good programming principles and the syntax and structure of C# programs, learning about each new C# feature becomes progressively easier. When you encounter a new control in the IDE, you probably can use it without understanding all the code generated in the background, but when you do understand the background, your knowledge of C# is more complete.

Continue to explore the Help facility in the Visual Studio IDE. Particularly, read the brief tutorials there. Also, you should search the Internet for C# discussion groups. C# is a new, dynamic language, and programmers pose many questions to each other online. Reading these discussions can provide you with valuable information and suggest new approaches to resolving problems.

## »TWO TRUTHS AND A LIE: CONTINUING TO LEARN ABOUT CONTROLS AND EVENTS

- 1. Now that you have completed this chapter, you are aware of all the available C# Controls in the Visual Studio IDE.
- 2. When you encounter a new control in the IDE, you probably can use it without understanding all the code generated in the background.
- 3. C# is a new, dynamic language, and programmers pose many questions to each other about C# online.

The lie is statement #1. If you examine the Visual Studio IDE, you will discover many additional Controls that contain hundreds of properties and events

## YOU DO IT

### CREATING DELEGATES

To demonstrate how delegates work, you will create two delegate instances in the next steps and assign different method references to them.

### To demonstrate delegates:

- 1. Open a new file in your text editor. Type the necessary using statement, then create a delegate that encapsulates a void method that accepts a double argument:
  
  ```csharp
  using System;
  delegate void DiscountDelegate(ref double saleAmount);
  ```

- 2. Begin creating a Discount class that contains a StandardDiscount() method. The method accepts a reference parameter that represents an amount of a sale. If the sale amount is at least $1000.00, a discount of 5% is calculated and subtracted from the sale amount; if the sale amount is not at least $1000, nothing is subtracted.
  
  ```csharp
  class Discount
  {
      public static void StandardDiscount
      (ref double saleAmount)
      {
          const double DISCOUNT_RATE = 0.05;
          const double CUTOFF = 1000.00;
          double discount;
          if(saleAmount >= CUTOFF)
              discount = saleAmount * DISCOUNT_RATE;
          else
              discount = 0;
          saleAmount -= discount;
      }
  }
  ```

- 3. Add a PreferredDiscount() method. The method also accepts a reference parameter that represents the amount of a sale and calculates a discount of 10% on every sale.
  
  ```csharp
  public static void PreferredDiscount(ref double saleAmount)
  {
      const double SPECIAL_DISCOUNT = 0.10;
      double discount = saleAmount * SPECIAL_DISCOUNT;
      saleAmount -= discount;
  }
  ```

- 4. Start a Main() method that declares variables whose values will be supplied by the user—a sale amount and a code. Declare two DiscountDelegate objects named firstDel and secondDel. Assign a reference to the StandardDiscount() method to one DiscountDelegate object and a reference to the PreferredDiscount() method to the other DiscountDelegate object.

```
public static void Main()
{
    double saleAmount;
    char code;
    DiscountDelegate firstDel, secondDel;
    firstDel = new DiscountDelegate(StandardDiscount);
    secondDel = new DiscountDelegate(PreferredDiscount);
}
```

- 5. Continue the `Main()` method with prompts to the user to enter a sale amount and a code indicating whether the standard or preferred discount should apply. Then, depending on the code, use the appropriate delegate to calculate the correct new value for `saleAmount`. Display the value and add closing curly braces for the `Main()` method and the class.

```
Console.Write("Enter amount of sale ");
saleAmount = Convert.ToDouble(Console.ReadLine());
Console.Write("Enter S for standard discount, " +
    "or P for preferred discount ");
code = Convert.ToChar(Console.ReadLine());
if(code == 'S')
    firstDel(ref saleAmount);
else
    secondDel(ref saleAmount);
Console.WriteLine("New sale amount is {0}",
    saleAmount.ToString("C2"));
}
}
```

- 6. Save the file as `DiscountDelegateDemo.cs`, then compile and execute it. Figure 12-25 shows the results when the program is executed several times.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_584_0.png)

Figure 12-25 Sample executions of DiscountDelegateDemo program

### CREATING A COMPOSED DELEGATE

When you compose delegates, you can invoke multiple method calls using a single statement. In the next steps, you will create a composed delegate to demonstrate how composition works.

### To create a composed delegate:

- 1. Open the DiscountDelegateDemo.cs file in your text editor. Immediately save it as DiscountDelegateDemo2.cs.

- 2. Within the Main() method, add a third DiscountDelegate object to the statement that declares the two existing versions, as follows:
  DiscountDelegate firstDel, secondDel, thirdDel;

- 3. After the statements that assign values to the existing DiscountDelegate objects, add statements that assign the firstDel object to thirdDel and then add secondDel to it through composition.
  thirdDel = firstDel;
  thirdDel += secondDel;

- 4. Change the prompt for the code, as follows, to reflect three options. The standard and preferred discounts remain the same, but the extreme discount (supposedly for special customers) provides both types of discounts, first subtracting 5% for any sale equal to or greater than $1000, and then providing a discount of 10% more.
  Console.Write("Enter S for standard discount, " + "P for preferred discount, " + "\nor X for eXtreme discount ");

- 5. Change the if statement so that if the user does not enter S or P, then the extreme discount applies.
  if(code == 'S')
  {
  firstDel(ref saleAmount);
  }
  else
  if(code == 'P')
  {
  secondDel(ref saleAmount);
  }
  else
  thirdDel(ref saleAmount);

- 6. Save the program, then compile and execute it. For reference, Figure 12-26 shows the complete program. Figure 12-27 shows the output when the program is executed several times. When the user enters a sale amount of $1000 and an S, a 5% discount is applied. When the user enters a P for the same amount, a 10% discount is applied. When the user enters X with the same amount, a 5% discount is applied, followed by a 10% discount, which produces a net result of a 14.5% discount.
