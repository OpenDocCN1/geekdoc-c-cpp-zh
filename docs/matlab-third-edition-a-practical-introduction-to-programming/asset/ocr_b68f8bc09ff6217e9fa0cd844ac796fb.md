If there is a string in which there are numbers separated by blanks, the str2num function will convert this to a vector of numbers (of the default type double). For example,

```
>> mystr = '66.2 111';
>> numvec = str2num(mystr)
numvec =
   66.2 111
>> sum(numvec)
ans =
   179
```

The str2double function is a better function to use in general than str2num, but it can only be used when a scalar is passed; it would not work, for example, for the variable mystr above.

# PRACTICE 7.7

Think about what would be returned by the following sequence of expressions and statements, and then type them into MATLAB to verify your results.

```
vec = 'yes or no';
isspace(vec)
all(isspace(vec)) ~= isspace(vec)
ischar(vec)
nums = [33 1.5];
num2str(nums)
nv = num2str(nums)
sum(nums)
```

# QUICK QUESTION!

Let's say that we have a string that consists of an angle followed by either 'd' for degrees or 'r' for radians. For example, it may be a string entered by the user.

```
degrad = input('Enter angle and d/r: ', 's');
```

Enter angle and d/r: 54r

How could we separate the string into the angle and the character, and then get the sine of that angle using either sin or sind, as appropriate (sin for radians or sind for degrees)?

# Answer

First, we could separate this string into its two parts:

```
>> angle = degrad(1:end-1)
angle =
   54
>> dorr = degrad(end)
dorr =
r
```