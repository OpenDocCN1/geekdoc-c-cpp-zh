# Exercises

1. Write a function `randletter` that will return a random lowercase letter of the alphabet. Do not build in the ASCII equivalents of any characters; rather, use built-in functions to determine them (e.g. you may know that the ASCII equivalent of 'a' is 97, but do not use 97 in your function; use a built-in function that would return that value instead).

2. A filename is supposed to be in the form `filename.ext`. Write a function that will determine whether or not a string is in the form of a name followed by a dot followed by a three-character extension. The function should return 1 for **logical true** if it is in that form or 0 for **false** if not.

3. The following script calls a function `getstr` that prompts the user for a string, error-checking until the user enters something (the error would occur if the user just hits the Enter key without any other characters first). The script then prints the length of the string. Write the `getstr` function.

```
thestring = getstr();
fprintf('Thank you, your string is %d characters long\n', ...
length(thestring))
```

4. Write a script that will, in a loop, prompt the user for four course numbers. Each will be a string of length 5 of the form 'CSI101'. These strings are to be stored in a character matrix.

5. Write a function that will receive two strings as input arguments and will return a character matrix with the two strings in separate rows. Rather than using the `char` function to accomplish this, the function should pad with extra blanks as necessary and create the matrix using square brackets.

6. Write a function that will generate two random integers, each in the inclusive range from 10 to 30. It will then return a string consisting of the two integers joined together (e.g. if the random integers are 11 and 29, the string that is returned will be '1129').

7. Write a script that will create x and y vectors. Then, it will ask the user for a color ('red', 'blue', or 'green') and for a plot style (circle or star). It will then create a string `pstr` that contains the color and plot style, so that the call to the `plot` function would be: `plot(x,y,pstr)`. For example, if the user enters 'blue' and '*', the variable `pstr` would contain 'b*'.

8. Assume that you have the following function and that it has not yet been called.

```
function strfunc(instr)
persistent mystr
if isempty(mystr)
    mystr = '';
end
mystr = strcat(instr,mystr);
fprintf('The string is %s\n',mystr)
end
```