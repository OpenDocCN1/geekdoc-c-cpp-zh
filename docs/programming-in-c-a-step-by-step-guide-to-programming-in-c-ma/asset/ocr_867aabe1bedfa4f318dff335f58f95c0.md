```
printf("Enter 1 to continue\\n"); scanf("%d",&n);
} while(n == 1);
```

```
printf("Enter 1 to pop an element\\n");
scanf("%d",&n);
while( n == 1)
{
top = pop(top,&value);
printf("The value popped is %d\\n",value);
printf("Enter 1 to pop an element\\n");
scanf("%d",&n);
}
printf("Enter 1 to continue\\n");
scanf("%d",&n);
} while(n == 1);
}
```

# ## 14.4.3 Applications of Stacks

One of the applications of the stack is in expression evaluation. A complex assignment statement such as a = b + c*d/ e–f may be interpreted in many different ways. Therefore, to give a unique meaning, the precedence and associativity rules are used. But still it is difficult to evaluate an expression by computer in its present form, called the infix notation. In infix notation, the binary operator comes in between the operands. A unary operator comes before the operand. To get it evaluated, it is first converted to the postfix form, where the operator comes after the operands. For example, the postfix form for the expression a*(b–c)/d is abc – *d/. A good thing about postfix expressions is that they do not require