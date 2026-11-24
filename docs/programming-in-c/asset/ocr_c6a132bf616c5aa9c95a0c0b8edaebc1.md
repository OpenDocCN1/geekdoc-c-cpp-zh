```
case 13:printf("\nTHIRTEEN\n") ;
break;
case 14:printf("\nFOURTEEN\n") ;
break;
case 15:printf("\nFIFTEEN\n") ;
break;
case 16:printf("\nSIXTEEN\n") ;
break;
case 17:printf("\nSEVENTEEN\n") ;
break;
case 18:printf("\nEIGHTEEN\n") ;
break;
case 19:printf("\nNINETEEN\n") ;
break;
}
else
printf("\nnumber outside range\n") ;
printf("\nenter y if you want to continue\n") ;
ch=getche();
if (ch!='y')
printf("\nEnd of session") ;
}
while (ch=='y') ;
}
```

```
Result of program
Type a number 1 to 99
123
number outside range
enter y if you want to continue
y
Type a number 1 to 99
78
SEVENTY EIGHT
enter y if you want to continue
y
Type a number 1 to 99
6
SIX
enter y if you want to continue
n
End of session
How does it work?
```

The entered number is checked. If it is 20 or above, the following action takes place. For instance, assume that a number 64 is entered. It is >= 20.

Therefore, m = num/10 will give m as 6. Hence, SIXTY will be printed (with a space at the end), corresponding to case 6.

Now, since num > 20, the second if condition will be true.