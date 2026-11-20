There it is—a nested If/Else statement! If Captain Snarf’s is closed, you run a nested If/Else statement to decide what to buy from the grocery store. Line 10 sets the variable hasPizza randomly to either 1 or 2. A 1 means that Longline still has frozen pizzas, and a 2 means the grocery store has run out. Run this program several times to see what you’ll pick up for dinner tonight.

But wait, your mom just realized that you might not have money, and she’s calling back: “Sorry, I forgot to tell you. If you don’t have enough money, just go to Steve’s house and have dinner there!” Now we have to add another level of nesting. Listing 8-5 shows you how to handle this situation:

```
1 ' SnarfPizza4.sb
2 TextWindow.Write("How many dollars do you have? ")
3 myMoney = TextWindow.ReadNumber()
4
5 If (myMoney >= 25) Then ' I have enough money
6   TextWindow.WriteLine("Is Snarf’s Pizza Open?")
7   TextWindow.Write("Enter 1 (for open) or 2 (for closed): ")
8   status = TextWindow.ReadNumber()
9
10 If (status = 1) Then ' Snarf’s is open
11   TextWindow.WriteLine("You bought a delicious pizza!")
12 Else ' Snarf’s is closed, so you’ll go to Longline
13   TextWindow.WriteLine("Snarf’s is closed. Try Longline Grocery.")
14   hasPizza = Math.GetRandomNumber(2) ' Checks your luck
15   If (hasPizza = 1) Then
16     TextWindow.WriteLine("You got a frozen pizza!")
17   Else
18     TextWindow.WriteLine("You got a bag of frozen chicken wings!")
19   EndIf
20 EndIf
21 Else ' I don’t have enough money
22   TextWindow.WriteLine("Go to Steve’s house for dinner ")
23   TextWindow.WriteLine("(it’s earthworm pizza night).")
24 EndIf
25 TextWindow.WriteLine("Time to go home!")
```

# Listing 8-5: More levels of nesting

Besides the fact that your mom cares about you, the point of the story is that the way you make decisions in a program is no different than how you make decisions in real life!