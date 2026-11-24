```
[deskCalc subtract: value2];
else if ( operator == '*' )
[deskCalc multiply: value2];
else if ( operator == '/' )
[deskCalc divide: value2];

NSLog(@"%.2f", [deskCalc accumulator]);
}

return 0;
}
```