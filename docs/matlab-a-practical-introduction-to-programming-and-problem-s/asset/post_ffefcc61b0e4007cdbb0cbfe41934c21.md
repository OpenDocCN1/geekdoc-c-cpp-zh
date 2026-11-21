
```matlab
>> [first blanks(5) last]
ans =
Bird       house
```

Displaying the transpose of the blanks function can also be used to move the cursor down. In the Command Window, it would look like this:

```matlab
>> disp([blanks(4) ''])

>>
```

This is useful in a script or function to create space in the output, and is essentially equivalent to printing the newline character four times.

The sprintf function works exactly like the fprintf function, but instead of printing it creates a string. Here are several examples in which the output is not suppressed so the value of the string variable is shown:

```matlab
>> sent1 = sprintf('The value of pi is %.2f', pi)
sent1 =
The value of pi is 3.14
```

```matlab
>> sent2 = sprintf('Some numbers: %5d, %2d', 33, 6)
sent2 =
Some numbers: 33, 6
```

```matlab
>> length(sent2)
ans =
23
```

In the following example, on the other hand, the output of the assignment is suppressed so the string is created including a random integer and stored in the string variable. Then, some exclamation points are concatenated to that string.

```matlab
>> phrase = sprintf('A random integer is %d', ...
round(rand*5+5));
>> strcat(phrase, '!!!!')
ans =
A random integer is 7!!!!
```

All of the formatting options that can be used in the fprintf function can also be used in the sprintf function.

## Applications of customized strings: prompts, labels, arguments to functions

One very useful application of the sprintf function is to include numbers in strings that are used for plot titles and axis labels. For example, assume that a file expnoanddata.dat stores an experiment number, followed by the experiment data. In this case the experiment number is “123,” and then the rest of the file consists of the actual data.

123 4 4.5 6 2.5 7.2 4.6 5.3

The following script would load these data and plot them with a title that includes the experiment number.

```matlab
% plotexpo.m
% This script loads a file that stores an experiment number
% followed by the actual data. It plots the data and puts
% the experiment # in the plot title

load expnoanddata.dat
experNo = expnoanddata(1);
data = expnoanddata(2:end);
plot(data, 'ko')
xlabel('Sample #')
ylabel('Weight')
title(sprintf('Data from experiment %d', experNo))
```

The script loads all numbers from the file into a row vector. It then separates the vector; it stores the first element, which is the experiment number, in a variable `experNo`, and the rest of the vector in a variable `data` (the rest being from the second element to the end). It then plots the data, using `sprintf` to create the title, which includes the experiment number as seen in Figure 7.1.

![](img/bc8d48fdf2085fada03ec857f02d9145_234_0.png)

FIGURE 7.1 Customized title in plot using sprintf

## PRACTICE 7.3

In a loop, create and print strings with file names file1.dat, file2.dat, and so on for file numbers 1 through 5.

## QUICK QUESTION!

How could we use the sprintf function in customizing prompts for the input function?

Answer: For example, if it is desired to have the contents of a string variable printed in a prompt, sprintf can be used.

```matlab
>> username = input('Please enter your name: ', 's');
Please enter your name: Bart
>> prompt = sprintf('%s, Enter your id #: ',username);
>> id_no = input(prompt)
Bart, Enter your id #: 177
id_no =
 177
```

Another way of accomplishing (in a script or function) would be:

```matlab
fprintf('%s, Enter your id #: ',username);
id_no = input(' ');
```

> Note: The calls to the sprintf and fprintf functions are identical except that the fprintf prints (so there is no need for a prompt in the input function), whereas the sprintf creates a string that can then be displayed by the input function. In this case using sprintf seems cleaner than using fprintf and then having an empty string for the prompt in input.

As another example, the following program prompts the user for endpoints (x1, y1) and (x2, y2) of a line segment, and calculates the midpoint of the line segment, which is the point (xm, ym). The coordinates of the midpoint are found by:

xm = 1/2(x1 + x2)   ym = 1/2(y1 + y2)

The script midpoint calls a function entercoords to separately prompt the user for the x and y coordinates of the two endpoints, calls a function findmid twice to calculate separately the x and y coordinates of the midpoint, and then prints this midpoint. When the program is executed, the output looks like this:

```matlab
>> midpoint
Enter the x coord of the first endpoint: 2
Enter the y coord of the first endpoint: 4
Enter the x coord of the second endpoint: 3
Enter the y coord of the second endpoint: 8
The midpoint is (2.5, 6.0)
```

In this example, the word ‘first’ or ‘second’ is passed to the entercoords function so that it can use whichever word is passed in the prompt. Two methods are shown to customize this prompt, using sprintf for the prompt and using fprintf and then an empty prompt (for no reason other than to demonstrate the differences).

```matlab
midpoint.m
% This program finds the midpoint of a line segment
[x1, y1] = entercoords('first');
[x2, y2] = entercoords('second');
midx = findmid(x1,x2);
midy = findmid(y1,y2);
fprintf('The midpoint is (%f, %f)\n',midx,midy)
```

```matlab
entercoords.m
function [xpt, ypt] = entercoords(word)
% entercoords reads in & returns the coordinates of
% the specified endpoint of a line segment
% Format: entercoords(word) where word is 'first'
% or 'second'
% Two different methods are used to customize the
% prompt to show the difference
fprintf('Enter the x coord of the %s endpoint: ', word)
xpt = input(' ');
prompt = sprintf('Enter the y coord of the %s endpoint: ', ...
word);
ypt = input(prompt);
end
```

```matlab
findmid.m
function mid = findmid(pt1,pt2)
% findmid calculates a coordinate (x or y) of the
% midpoint of a line segment
% Format: findmid(coord1, coord2)
mid = 0.5 * (pt1 + pt2);
end
```

## 7.2.3 Removing white space characters

MATLAB has functions that will remove trailing blanks from the end of a string and/or leading blanks from the beginning of a string.

The deblank function will remove blank spaces from the end of a string. For example, if some strings are padded in a character matrix so that all are the same length, it is frequently desired to then remove those extra blank spaces to use the string in its original form.

```matlab
>> names = char('Sue', 'Cathy', 'Xavier')
names =
Sue
Cathy
Xavier
>> name1 = names(1,:)
name1 =
Sue
>> length(name1)
ans =
6
>> name1 = deblank(name1);
>> length(name1)
ans =
3
```

> **Note**
> The deblank function only removes trailing blanks from a string, not leading blanks.

The strtrim function will remove both leading and trailing blanks from a string, but not blanks in the middle of the string. In the following example, the three blanks in the beginning and four blanks in the end are removed, but not the two blanks in the middle. Highlighting the result in the Command Window with the mouse would show the blank spaces.

```matlab
>> strvar = [blanks(3) 'xx' blanks(2) 'yy' blanks(4)]
strvar =
xx yy
>> length(strvar)
ans =
13
>> strtrim(strvar)
ans =
xx yy
>> length(ans)
ans =
6
```

## 7.2.4 Changing case

MATLAB has two functions that convert strings to all uppercase letters, or all lowercase, called upper and lower.

```matlab
>> mystring = 'AbCDEfgh';
>> lower(mystring)
ans =
abcdefgh
```

```matlab
>> upper(ans)
ans =
ABCDEFGH
```

## PRACTICE 7.4

Assume that these expressions are typed sequentially in the Command Window. Think about it, write down what you think the results will be, and then verify your answers by actually typing them.

```matlab
wxyzstring = '123456789012345';
longstring = ' abc de f '

length(longstring)

shortstring = strtrim(longstring)

length(shortstring)

upper(shortstring)

news = sprintf('The first part is %s', ...
shortstring(1:3))
```

## 7.2.5 Comparing strings

There are several functions that compare strings and return logical true if they are equivalent, or logical false if not. The function strcmp compares strings, character by character. It returns logical true if the strings are completely identical (which infers that they must be of the same length, also) or logical false if the strings are not the same length or any corresponding characters are not identical. Note that for strings, these functions are used to determine whether strings are equal to each other or not, not the equality operator ==. Here are some examples of these comparisons:

```matlab
>> word1 = 'cat',
>> word2 = 'car',
>> word3 = 'cathedral',
>> word4 = 'CAR',
>> strcmp(word1,word2)
ans =
0

>> strcmp(word1,word3)
ans =
0
```
