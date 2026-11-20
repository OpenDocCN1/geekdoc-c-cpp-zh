
7 TextWindow.WriteLine("A hungry man is an angry man.")
8 TextWindow.Pause()
9
10 TextWindow.WriteLine("Love your enemies. They hate that.")

### Listing 6-3: Demonstrating the Pause() method

After showing the first wise saying (line 4), the program calls Pause() to give the user time to read it (line 5). This displays “Press any key to continue . . .” and waits for the user to press a key. When the user presses a key, the program displays the next bit of wisdom (line 7) and pauses again (line 8). The program continues to do this until the last statement is executed! Add more wise sayings to this program, and then share it with someone!

What if you want to display a statement other than “Press any key to continue . . .” such as “Press any key to see the next line of wisdom . . .”? Well, Small Basic provides you with the PauseWithoutMessage() method for this purpose. You can write a custom prompt using Write() or WriteLine() as usual, and then call PauseWithoutMessage() to wait for the user. Try it out. Replace the calls to Pause() in lines 5 and 8 with these statements:

```
TextWindow.WriteLine("Press any key to see the next line of wisdom...")
TextWindow.PauseWithoutMessage()
```

Your program runs the same way as before but uses a more descriptive prompt.

## Working with User Input

Let’s put your new knowledge to use by writing a couple of programs that read input from a user, process the input, and display the output back to the user.

### Converting Fahrenheit to Celsius

Next, you’ll create a program that converts a temperature from degrees Fahrenheit to degrees Celsius. The program prompts the user for the temperature in Fahrenheit and then converts it to Celsius using this formula:

C = (5 / 9) × (F – 32)

Run the program in Listing 6-4 several times to see how it works. To use the degree symbol, press and hold the ALT key, type 248 on your numeric keypad, and then release the ALT key.

```
1 ' Fahrenheit2Celsius.sb
2 TextWindow.Write("Enter a temperature in °F: ")
3 F = TextWindow.ReadNumber()
4 C = (5 / 9) * (F - 32)
5 C = Math.Round(C) ' Rounds to nearest integer
6 TextWindow.WriteLine( F + " F = " + C + " C")
```

### Listing 6-4: Converting Fahrenheit to Celsius

First, the program prompts the user to enter a temperature. When they press ENTER, their input is assigned to the variable F. Your program then converts the value stored in F to Celsius and stores the result in variable C (which is all done in line 4). Next, the program uses Math.Round() on line 5 to take the current value of C, round it to the nearest integer, and store the rounded value in C, which replaces the old value of C. You'll learn more about the Round() method in Chapter 7, but we use it here to make the program's output easier to read. Finally, your program displays the output (line 6).

> **TRY IT OUT 6-1**
> 
> Try to guess what does the following program does. Run it to check your answer:
> 
> ```smallbasic
> TextWindow.Write("How old are you? ")
> age = TextWindow.ReadNumber()
> TextWindow.WriteLine("In ten years, you'll be " + (age + 10) )
> TextWindow.WriteLine("Wow! You'll be so old!")
> ```

### Averaging Numbers

Let's write a program that finds the average of four numbers provided by the user. There are a couple ways to do this; the first is to use five variables, as shown in Listing 6-5:

```
1 ' Avg1.sb
2 TextWindow.Write("Enter four numbers. ")
3 TextWindow.WriteLine("Press <Enter> after each one: ")
4 n1 = TextWindow.ReadNumber()
5 n2 = TextWindow.ReadNumber()
6 n3 = TextWindow.ReadNumber()
7 n4 = TextWindow.ReadNumber()
8 avg = (n1 + n2 + n3 + n4) / 4
9 TextWindow.WriteLine("Average = " + avg)
```

### Listing 6-5: Finding the average of four numbers

Look at the output when we enter 10, 20, 15, and 25:

```
Enter 4 numbers. Press <Enter> after each one:
10
20
15
25
Average = 17.5
```

The program prompts the user to enter four numbers and press ENTER after each number. It reads these numbers, one by one, and saves them in four variables: n1, n2, n3, and n4 (lines 4–7). It then computes the average of these numbers, saves the average in the variable avg (line 8), and displays the result (line 9).

Listing 6-6 shows a different way to write this program. Enter this program, and then run it. This time you’ll use just one variable named sum:

```
1 ' Avg2.sb
2 TextWindow.Write("Enter 4 numbers. ")
3 TextWindow.WriteLine("Press <Enter> after each one: ")
4 sum = TextWindow.ReadNumber()
5 sum = sum + TextWindow.ReadNumber()
6 sum = sum + TextWindow.ReadNumber()
7 sum = sum + TextWindow.ReadNumber()
8 TextWindow.WriteLine("Average = " + sum / 4)
```

### Listing 6-6: Finding the average of four numbers using an accumulator

To understand how the program works, let’s say the user entered the numbers 10, 20, 15, and 25 in response to the prompt. So, in line 5, sum becomes 10. In line 5, the second number (20) is added to the first number (10) and saved to the sum variable (totaling 30). In lines 6–7, the third number (15) and fourth number (25) are added to sum (totaling 70). The program then displays the average, which is sum / 4, to the user (line 8).

Because of how the sum variable keeps adding input to itself (or accumulating), it’s known as an accumulator (also known as a running sum). (This might be similar to how you accumulate hairbands or Pokémon cards, but these numbers only take up computer memory and don’t clutter your room.)

### Reading Text

Next, let’s write a simple program that makes silly sentences using the words in Shakespeare’s famous quote: “To be or not to be: that is the question.” You’ll ask the user to enter two verbs and a noun, and then you’ll use these entries to replace the words be, be, and question in Shakespeare’s quote.

Listing 6-7 shows the complete program:

```
1 ' Silly.sb
2 TextWindow.Write("Please enter a verb: ")
3 verb1 = TextWindow.Read()
4
5 TextWindow.Write("Please enter another verb: ")
6 verb2 = TextWindow.Read()
7
8 TextWindow.Write("Now, please enter a noun: ")
9 noun = TextWindow.Read()
10
11 TextWindow.Write("To " + verb1)
12 TextWindow.Write(" or not to " + verb2 + ".")
13 TextWindow.Write(" that is the " + noun + ".")
14 TextWindow.WriteLine("")
```

### Listing 6-7: Silly Shakespeare lines

When we ran this code, we entered eat, swim, and cow. This is the output:

```
Please enter a verb: eat
Please enter another verb: swim
Now, please enter a noun: cow
To eat or not to swim: that is the cow.
```

Try it out, and then come back. We'll wait. Are you back? Was your output funnier than ours? Well, go show someone!

### TRY IT OUT 6-2

Write an interactive Mad Libs-style program in which you ask the user to enter the name of their favorite princess (such as Snow White), something evil, the name of a school for the princesses, something yummy, a name for a short wizard, something so valuable that they'd never sell it, a verb, small creatures, and a superhero's power.

Then display the following story for the user, and replaced the bracketed terms with the user's input:

“Princess [PrincessName] was traveling through the forest when suddenly the evil [SomethingEvil] jumped out at her and offered her an apple. Princess [PrincessName] refused, because her mother sent her to [NameOfSchool], where she learned that you don't take unwrapped food from strangers (it could be poisoned). So Princess [PrincessName] continued through the woods until she came upon a house made of [SomethingYummy]! Not wanting to damage private property, she kept walking. Next, Princess [PrincessName] came upon a spinning wheel where a short man named [ShortWizardName] tempted her to use a magic spinning wheel to make gold (in exchange for her [SomethingValuable]). But Princess [PrincessName]'s mother had already told her that an evil fairy had cast a spell on her when she was a baby and that she'd [Verb] forever if she pricked her finger on a spinning wheel. So Princess [PrincessName] kept walking and arrived safely home to a cottage with seven [SmallCreatures], where she locked herself in her room for the rest of her life because she had the power of [SuperheroPower].”

Then make your own interactive story program with a new character (like a hero, ninja, pirate, or My Little Pony), and share it!
