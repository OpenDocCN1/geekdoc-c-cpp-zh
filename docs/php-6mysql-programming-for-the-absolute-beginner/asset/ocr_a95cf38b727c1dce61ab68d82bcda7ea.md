![](bbox=[0.11, 0.11, 0.21, 0.17])

Notice the trick I used to make the actual dollar sign show up in the quotation mark in the following line:

```
\$a is "$a", and<br />
```

When PHP sees a dollar sign inside quotation marks, it usually expects to be working with a variable. Sometimes (as in this case) we really want to print a dollar sign. You can precede a dollar sign with a backslash to have the sign appear. So, print $a prints the value of the variable $a, but print \$a prints the value "$a".

# RETURNING TO THE PETALS GAME

At the beginning of this chapter, I showed you the Petals Around the Rose game. This game uses all the skills you have learned so far, including the new concepts from this chapter. If you haven't already done so, play the game now so you can see how it works.

Here's the basic plan of the Petals game: Each time the page is drawn, it randomly generates five dice and calculates the correct number of petals based on a super-secret formula. The page includes a form that has a text area called guess for the user to enter the answer. The form also includes a hidden field called numPetals, which tells the program what the correct answer was.

# CAN'T THE PROGRAM REMEMBER THE RIGHT ANSWER?

Since the program generated the correct answer in the first place, you might be surprised to learn that the right answer must be hidden in the web page and then retrieved by the same program that generated it. Each contact between the client and the server is completely new.

When the user first plays the game, the page is sent to the browser and the connection is completely severed until the user hits the Submit button. When the user submits the form, the Petals program starts over again. It's possible the user plays the game right before he goes to bed, then leaves the page on the computer overnight. Meanwhile, a hundred other people might use the program. For now, use hidden data to help keep track of the user's situation. Later in this book, you learn some other clever methods for keeping track of the users' situations.