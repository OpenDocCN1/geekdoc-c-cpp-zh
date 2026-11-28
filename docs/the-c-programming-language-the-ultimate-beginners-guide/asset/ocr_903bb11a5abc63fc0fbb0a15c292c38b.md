```
17
18		return(0);
19	}
20
21
```

At line 13, add if(t == ch) and then break. If you don't put the two equal signs in there, what you get is an assignment. In C, assignments always evaluate true. Don't forget about the semi-colon after the break statement. Save, build and run the code.

Remember to check these two items in a for statement: the looping condition and the iteration. If either is off, the loop would go on forever. The compiler doesn't check for flaws in logic. That's your job. A good tip is to read the for statement. Set t equal to character a. While t is less than or equal to character z, increment t.

If you change the condition to just t=z for example, it would evaluate true and the loop would run forever. So watch your conditions and your iterations.