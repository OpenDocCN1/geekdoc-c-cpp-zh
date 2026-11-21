Sometimes the **otherwise** clause is used for the error message. For example, if the user is supposed to enter only a 1, 3, or 5, the script might be organized as follows:

```
```
switcherror.m
% Example of otherwise for error message
choice = input('Enter a 1, 3, or 5: ');
switch choice
    case 1
        disp('It's a one!!!')
    case 3
        disp('It's a three!!!')
    case 5
        disp('It's a five!!!')
    otherwise
        disp('Follow directions next time!!!')
end
```
```

In this example, actions are taken if the user correctly enters one of the valid options. If the user does not, the **otherwise** clause handles printing an error message. Note the use of two single quotes within the string to print a single quote.

```
```
>> switcherror
Enter a 1, 3, or 5: 4
Follow directions next time!!!
```
```

# 3.6 THE MENU FUNCTION

MATLAB has a built-in function called **menu** that will display a Figure Window with pushbuttons for the options. The first string passed to the menu function is the heading (an instruction), and the rest are labels that appear on the pushbuttons. The function returns the number of the button that is pushed. For example,

```
```
>> mypick = menu('Pick a pizza', 'Cheese', 'Shroom', 'Sausage');
```
```

will display the Figure Window seen in Figure 3.1 and store the result of the user's button push in the variable **mypick**.

![](bbox=[0.1, 0.65, 0.26, 0.83])

**FIGURE 3.1** Menu in Figure Window

There are three buttons, the equivalent values of which are 1, 2, and 3. For example, if the user pushes the “Sausage” button, **mypick** would have the value 3:

```
```
>> mypick
mypick =
     3
```
```