```
if(x>0)
break;
i++; // The increment operator will increase the value of i every time.
}
i==6? printf("end normally"):printf("applied break");
}
```

The brake will always be used only with if

# Switch Control Instruction

With the help of if else, we are able to select one of the two options. And then we can take the decision. That we have to execute the first office. Or another one to execute. But sometimes we get more than two options. If their are more than two option. And one of them has to be executed with the help of ifelse. So we have to nest ifelse. But if options is even more. Then we have a method in C language. Which is called switch control instruction. Now let's look at its syntax.

```
switch(expression)
{
case constant:code;
case constant:code;
case constant:code;
case constant:code;
default:code;
}
```

In this syntax we will find three keywords. switch, case, default

An expression will be written in perantheses after the switch keyword. And then the result of this expression will be extracted. Then we will get a constant value by calculating. And inside the body of the switch we have written many case statements. After each case keyword, we must have written a constant giving a space. And the constant written after