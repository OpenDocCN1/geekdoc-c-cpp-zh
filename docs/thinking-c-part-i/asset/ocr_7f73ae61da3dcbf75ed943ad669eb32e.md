As I said, statements usually come in pairs and if the output symbol is << then correspondingly the input symbol should be >> and in fact that is the symbol that specifies the direction of input. Of course it would not make much sense if the word used to begin the sentence is cout as this implies the program is producing some sort of output. Again, what would you guess is the word for input?

If you guessed cin you would be correct. We have the beginning word of the input sentence and the symbols used in that sentence. All that remains is where to put the data once the data is received. Well in the case of the output sentence, when the data was to be output from a variable, the next item in the sentence was a variable name (in case output came from the variable). Data going into your program must go into memory, and the way that you access memory is with a variable name. Therefore, the input sentence must look something like:

```
cin >> aVariableName;
```

This is an example of an input sentence.

When using an input sentence in a program, when the computer runs that sentence it will seem to stop all activity. Why is that? Because when you use the input sentence the computer is waiting for you to input something. Until you do that the computer will sit and wait for some input to be entered using the keyboard.

What does this look like if you are going to be the computer? When you run an input statement, you wait until data is input. How can you get input data? Well you can make it like a game. Get someone to help you and whenever the program asks for input, have them tell you what the input should be. This is extremely useful when you are trying to figure out why a program does not work the way you expect it to work. If your partner gives you “bad” data, you will get to see what your computer does when it receives bad data from input. In this case “bad” data would be data that is unexpected or incorrect in some way.

There is a tendency for your input helper to do a number of different things when helping you to test your program by providing data. First they may opt to give you data that is all bad. Now you may not even check for bad data so your program may not do anything. You need to account for bad data and this is an important oversight when writing any computer program. On the other hand your helper may give you only good data. This is not the next situation either. If you always receive data that is good, how will you know if you can handle bad data? Your helper should always give a mixture of good and bad data. One way to insure