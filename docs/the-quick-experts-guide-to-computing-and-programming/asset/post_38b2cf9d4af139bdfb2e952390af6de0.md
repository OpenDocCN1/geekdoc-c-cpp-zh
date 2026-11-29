
- Calculate answer to question
- Store calculated answer in CompAnswer variable
- If UserAnswer = CompAnswer then
- Score = Score + 1
- Next question
- Else
- Lives = Lives -1

When broken down to this level, pseudo code begins to look very similar to actual programming syntax. In fact your pseudo code is actually just an algorithm (see pages 12-13).

Having your ideas written down to pseudo code level can help a great deal when it comes to developing the actual program. Looking at the above pseudo code, we can easily begin to see what syntax we might use in our program.

Remember, one person’s pseudo code may vary from another’s. The important thing is that the flowchart and the pseudo code work logically and make sense. If you are working on this with a friend, then it is possible to compare your work with theirs. Perhaps you can compare the efficiency of your algorithms.

![](img/fa837e6e349b0b7e10a4abac6b926c56_26_0.png)

## COMPLEX GAMES

The key thing about making a game is that it’s not always just a simple series of steps. Games can become quite complex. As you become more confident in your programming skills, you can begin to think about the following:

- The characters in your game: What is the purpose of each character? What does each character do? How do the different characters interact with each other? What instructions will need to be given to the characters?
- The objects in your game: What is the purpose of each object? i.e. a golden star may be a reward to be found and collected that will boost a user’s points. Do the objects have any particular uses?
- The gameplay environment: Are there multiple levels? How do you progress from one level to another? Do certain areas within the game environment trigger special activities?

### QUICK EXPERT SUMMARY

- Think about what interests you and what sort of game you might want to produce.
- Plan, plan, plan by:
  - plotting the stages of your game in a top-down approach or flowchart.
  - writing out your game in pseudo code.
- As you become more confident, use each stage to help you create more complex games.

## TELL ME A JOKE

### ADDING SOURCE CODE

So, you've come up with your idea, done your flowchart and written your pseudo code. Now things start to get interesting. We're going to write a short program, which can tell us some jokes.

We've learnt a lot so far about working with Python and using the print function on the input and print lines. Now let's familiarise ourselves with the Python file editor (IDLE). If you have the IDLE open then you can simply select **File** and then **New File** to open the file editor window.

![](img/fa837e6e349b0b7e10a4abac6b926c56_28_0.png)

> **SAY WHAT?** Did you know that Guido van Rossum named Python after Monty Python's Flying Circus, the smash hit British comedy show?

![](img/fa837e6e349b0b7e10a4abac6b926c56_28_1.png)

Enter the following source code in the new file editor window:

## Chapter 4

```
1. print ('What did the spider do on the computer?')
2. input()
3. print ('Made a website')
4. input()
5. print('Why does the computer keep sneezing?')
6. input()
7. print('It has a virus!')
8. print()
9. print('What is a cow\'s favourite day?')
10. input()
11. print('Moo-year\'s Day')
12. print()
13. print('What do you call an underwater spy?')
14. input()
15. print('James Pond!')
16. print()
17. print('Knock Knock')
18. input()
19. print('Who\'s there?')
20. input()
21. print('Ashe')
22. input()
23. print('Ashe who?')
24. print('Bless you!')
25. print()
26. print('Knock Knock')
27. input()
28. print('Who\'s there?')
29. input()
30. print('Who')
31. input()
32. print('Who who?')
33. print('Is there an owl in there?')
```

![](img/fa837e6e349b0b7e10a4abac6b926c56_29_0.png)

![](img/fa837e6e349b0b7e10a4abac6b926c56_29_1.png)

Examine lines 1 to 4 in the source code. Because we don't want to reveal the punchline of the joke immediately, we have placed an input() function after the first line of the joke. At this stage the user can press the Enter key and it will reveal the next line of the joke or, if they wish, they can enter a string of text (such as: I don't know, what did the spider do on the computer?). However, because we haven't told the computer to store the text it will just forget it as we move on.

Now take a look at lines 9, 19 and 28. In each case you will find a backslash in the middle of the sentence. This has been done because we need an apostrophe in our sentence and in order for the computer to print it we must put a backslash in before it. When you run the code it will not print the backslash and you will see the sentence as normal. The backslash is known as an escape character.

In order to run your program, you can now press F5 on your keyboard or select Run and then select Run Module F5.

## THE BOFFIN BIT

### ESCAPE CHARACTERS IN PYTHON

![](img/fa837e6e349b0b7e10a4abac6b926c56_30_0.png)

| Escape Character | |
|---|---|
| \t | Action taken: Tab |
| \\ | Punctuation printed: \ |
| \' | Punctuation printed: ' |
| \" | Punctuation printed: \" |
| \n | Action taken: New line |

## PERSONALISE THE GAME

![](img/fa837e6e349b0b7e10a4abac6b926c56_31_0.png)

Can we extend the program? How could we adapt it in some way? Two simple adaptations can make the program more personal and interactive. The first would be to welcome the user with their own name and for the second we can ask them if they would like to read the Knock, Knock jokes or not. See pages 32–36 for a detailed explanation of the code.

The modified code would be:

```
1. print('Hello, what is your name?')
2. name=input()
3. print('Hello', name, 'I hope you are well today. Let\'s make you laugh with a few jokes')
4. print()
5. answer='N'
6. print ('What did the spider do on the computer?')
7. input()
8. print ('Made a website')
9. print()
10. print('Why does the computer keep sneezing?')
11. input()
12. print('It has a virus!')
13. print()
14. print('What is a cow\'s favourite day?')
15. input()
16. print('Moo-year\'s Day')
17. print()
18. print('What do you call an underwater spy?')
19. input()
20. print('James Pond!')
21. print()
22. print('Would you like to hear some Knock, Knock jokes now? enter Y for yes and N for no')
23. answer=input()
24. if answer=='Y' or answer=='y':
25.     print('Knock, Knock')
26.     input()
27.     print('Who\'s there?')
28.     input()
29.     print('Ashe')
30.     input()
31.     print('Ashe who?')
32.     print('Bless you!')
33.     print()
34.     print('Knock, Knock')
35.     input()
36.     print('Who\'s there?')
37.     input()
38.     print('Who')
39.     input()
40.     print('Who who?')
41.     print('Is there an owl in there?')
42.     print('That\'s the end, thank you ',name,'bye bye for now.')
43. else:
44.     print ('Bye Bye', name, 'thank you for listening to my jokes')
```

![](img/fa837e6e349b0b7e10a4abac6b926c56_32_0.png)

![](img/fa837e6e349b0b7e10a4abac6b926c56_32_1.png)

### Welcoming the user with a personal message

- 1. print('Hello, what is your name?')
- 2. name=input()
- 3. print('Hello', name, 'I hope you are well today. Let\'s make you laugh with a few jokes')
- 4. print()
- 5. answer='N'

So, the first line is pretty straightforward. It’s a simple print line that asks the user their name. It’s the second line that we need to consider. This line declares a variable called ‘name’ and sets its value to be whatever is entered by the user in response to the question on line 1. So, in this example, it will store the user’s name as they enter it.

## THE BOFFIN BIT

### SO WHAT IS A VARIABLE?

![](img/fa837e6e349b0b7e10a4abac6b926c56_33_0.png)

A variable is an item of data that will change. In programming we reserve a small amount of memory and call it something that we can reference it by. In the example on page 30, the variable is called ‘name’. The variable will store the data that is assigned to it, and what it stores can change throughout the program.
