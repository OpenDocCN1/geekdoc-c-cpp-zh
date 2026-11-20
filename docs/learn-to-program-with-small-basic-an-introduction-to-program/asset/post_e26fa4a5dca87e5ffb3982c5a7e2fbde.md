
sixth digits, and so on. If any two digits in the comparison aren't equal, the number isn't a palindrome. As the figure illustrates, you can access the digits you want to compare by using two variables (pos1 and pos2), which move in opposite directions. The first variable (pos1) starts at the first digit and moves forward, and the second variable (pos2) starts at the last digit and moves backward. The number of required comparisons is at most one-half the number of digits in the input number. In this example, you need at most four comparisons because the input number has eight digits. The same logic applies if the input integer has an odd number of digits, because the digit in the middle of the number doesn't need to be compared. Listing 18-6 shows the complete program. The comments should help you understand how the program works.

```
' Palindrome.sb
Again:
TextWindow.WriteLine("")
TextWindow.Write("Enter a number: ")
ans = TextWindow.ReadNumber() ' Saves user's input in ans

length = Text.GetLength( ans ) ' Number of digits of input number
pos1 = 1 ' Sets pos1 to read first digit
pos2 = length ' Sets pos2 to read last digit

For N = 1 To (length / 2) ' Repeats (length/2) comparisons
    ch1 = Text.GetSubText(ans, pos1, 1) ' Reads digit at position pos1
    ch2 = Text.GetSubText(ans, pos2, 1) ' Reads digit at position pos2
    If ( ch1 <> ch2 ) Then ' Not equal and so no need to continue
        TextWindow.WriteLine(ans + " isn't a palindrome." ) ' Shows result
        Goto Again
    EndIf
EndFor

TextWindow.WriteLine(ans + " is a palindrome.")
Goto Again
```

### Listing 18-6: Testing whether a number input by the user is a palindrome

Here's a sample run of this program:

```
Enter a number: 1234321
1234321 is a palindrome.

Enter a number: 12345678
12345678 isn't a palindrome.
```

## TRY IT OUT 18-6

Another way to create the program in Listing 18-6 is to reverse the input string, and then compare the reversed string with the original. Create a new palindrome checker program using this method.

## Igpay Atinlay

Let's teach the computer a language game called *pig latin*. The rules for creating pig latin words are simple. To convert a word into pig latin, move the first letter to the end and add the letters *ay* after it. So, the word *talk* becomes *alktay*, *fun* becomes *unfay*, and so on. Can you decipher the original title of this section?

Figure 18-5 shows the strategy you'll use to convert a word into pig latin, using the word *basic*.

![](img/4f18c322037ed1f8f46837dd6e5e99d0_289_0.png)

- 1. Extract substring (from letter 2 to the end) and assign it to the output string.
- 2. Append the first letter to the output string.
- 3. Append "ay" to the output string.

### Figure 18-5: Translating an English word into pig latin

You first extract the substring from the second character to the end and assign it to the output string. You then add the first letter in the input string to the output, followed by *ay*. Enter the code in Listing 18-7 to implement these steps:

```
' PigLatin.sb
TextWindow.Title = "Pig Latin"

While ("True")
    TextWindow.Write("Enter a word: ")
    word = TextWindow.Read()

    pigLatin = Text.GetSubTextToEnd(word, 2) ' Gets chars 2 to end
    pigLatin = pigLatin + Text.GetSubText(word, 1, 1) ' Appends first character
    pigLatin = pigLatin + "ay" ' Appends "ay"
    TextWindow.WriteLine(pigLatin)
    TextWindow.WriteLine("")
EndWhile
```

### Listing 18-7: Converting a word entered by the user into pig latin

The program runs an infinite loop to allow the user to try different words (line 4). After reading the input word from the user (line 6), extract the substring that starts at position 2 (that is, from the second character to the end of the input word) and assign it to pigLatin. Then extract the first letter from word and append it to pigLatin (line 9), followed by "ay" (line 10). We display the pig latin word (line 11) followed by an empty line (line 12) and go for another round. *Congratulationsay! Ouyay ishedmay ouryay ngrampay!*

## TRY IT OUT 18-7

Write a program that takes a pig latin word as input and shows its original English word.

## Fix My Spelling

Now we'll develop a game that displays misspelled words and asks the player to enter the correct spelling. The game creates misspelled words by inserting a random letter at a random position in an English word. There could be more than one correct spelling of misspelled simple words. For example, if the original word is *wall* and the game displays *mwall*, either *mall* or *wall* could be correct. To keep the game simple, we'll ignore that possibility and insist on a particular spelling for the correct answer. Do you see the misspelling in this section's title?

First, we select the word to be misspelled from a predefined array of words and save the selected word in a variable named strIn. Then we pick a random character randChar to insert into strIn. The insertion position charPos is a random number between 1 and the length of strIn. Figure 18-6 shows the process of generating the misspelled word strOut.

![](img/4f18c322037ed1f8f46837dd6e5e99d0_290_0.png)

### Figure 18-6: Illustrating the process of generating misspelled words

We first extract the substring from letter 1 to the letter at position charPos – 1 and assign it to strOut (this makes strOut = “he”). We then append randChar to strOut (this makes strOut = “hew”). We extract the substring from position charPos to the end (“lp” in this case) and append it to strOut (this makes strOut = “hewlp”). Listing 18-8 shows the complete program. Make sure you download and open FixMySpelling.sb in the Chapter 18 folder to get the full listing that we wrote for this program.

```
1 ' FixMySpelling.sb
2 words = "1:mountain;2:valley;...;22:animation; " ' See the file for the full
3 list
4
5 While ("True") ' Runs forever
6 strIn = words[Math.GetRandomNumber(Array.GetItemCount(words))]
7 randChar = Text.GetCharacter(36 + Math.GetRandomNumber(26))
8 charPos = Math.GetRandomNumber(Text.GetLength(strIn))
9   strOut = Text.GetSubText(strIn, 1, charPos-1)
10  strOut = strOut + randChar
11  strOut = strOut + Text.GetSubTextToEnd(strIn, charPos)
12
13
14  TextWindow.WriteLine("Enter correct spelling for [" + strOut + "]: ")
15  ans = TextWindow.Read()
16  ans = Text.ConvertToLowerCase(ans)
17  If (ans = strIn) Then
18      TextWindow.WriteLine("Good Job!")
19  Else
20      TextWindow.WriteLine("Incorrect. It is " + strIn + ".")
21  EndIf
22  TextWindow.WriteLine("")
```

### Listing 18-8: Creating misspelled words and asking the player to fix them

The words array contains the words for this game (line 2). The program randomly picks a word from the words array and saves that word as strIn (line 5). Note how we used the array’s item count to set the upper limit of the random number. The program then selects a random letter, charNum, from the alphabet (line 6). It does that by getting a random number from 1 to 26 and adding 96 to it; this gives you a random number between 97 (the code point for letter a) and 122 (the code point for letter z). Next, the program picks a random position, charPos, in strIn (line 7): This is the position where the random character is inserted. Then the program creates the misspelled word and stores it in strOut (lines 9–11).

In line 13, the program asks the player to enter the correct spelling. It reads the user’s answer (line 14) and converts it to lowercase (line 15). It then compares the answer with the correct word (line 16). If the player’s answer matches the original word, the game displays “Good Job!” (line 17). Otherwise, the game displays the error message and shows the correct spelling (line 19). In both cases, the program displays an empty line (line 21), and the loop repeats to give the user a new misspelled word.

Here is a sample run of this program:

```
Enter correct spelling for [mirror]: mirror
Incorrect. It is mirror.

Enter correct spelling for [inteorface]: interface
Good Job!
```

## TRY IT OUT 18-6

Update the program in Listing 18-8 so the misspelled word contains two additional random letters instead of just one. Also, add more words to the list for more variety. Hint: You’ll need to increase the GetRandomNumber() value to match the new number of words.
