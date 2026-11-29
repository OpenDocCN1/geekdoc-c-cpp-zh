![](bbox=[0.02, 0.03, 0.2, 0.55])

The diamond shape is known as a decision box. In programming it is usually represented as an If statement. If statements in programming allow the program to follow an alternative path. So, if the answer to a question is yes, one path is followed, if the answer to a question is no, a different path is followed. In our Tell Me A Joke program this is covered on lines 22–44.

The first part of this is to ask the user if they want to read any 'Knock, Knock' jokes, and then to store that answer in a variable. The code for this is:

```
```
22.    print('Would you like to hear some Knock,
        Knock jokes now? enter Y for yes and N for
        no')
23.    answer=input()
```
```

The variable called 'answer' will store whatever the user types in; this should be a Y or an N to represent the answers yes or no.

Line 24 then begins the IF statement.

```
```
24.    if answer=='Y' or answer=='y':
```
```

Note, the double '='. The equals sign is used once to assign a value, for example lines 2 and 5 in the code. When used twice it's almost like asking the question 'is it equal to?'. So, the IF statement above is really saying "If [the variable] answer is equal to Y or [the variable] answer is equal to y then..." This will recognise the user's response as 'yes' whether they enter the letter 'y' in upper case or lower case.

Lines 43 and 44 simply print a goodbye message if the user enters 'N' instead.

![](bbox=[0.08, 0.6, 0.42, 0.98])