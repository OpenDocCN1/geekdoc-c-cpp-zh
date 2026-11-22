```
{
    r=num%10;
    sum=sum+r;
    num=num/10;
}
if(sum>9)
    num=sum;
}while(num>9);
cout<<"Sum of digits up to single digit"
    <<"is :-"<<sum<<endl;
}
```

OUTPUT :
Enter the number
4275
Sum of digits up to single digit :- 9

![](bbox=[0.225, 0.432, 0.772, 0.532])

Figure 3.55. Output screen of program.

EXPLANATION : For example, number is 4275 then sum of digits is 4+2+7+5=18. As 18 is more than 9 we repeat the process and get the result 1+8 = 9. This time answer is in single digit so we stop the process. In the program for finding sum of digits we have used while loop but for sum of digits up to single digit we have used do-while loop. When sum>9, sum is assigned to num and for this num, sum of digits are determined using do-while.

# 3.8 POINTS TO PONDER

+   - The assignment operator (=), which has two operands on each side. The value of the right-side operand is assigned to the operand on the left side.
+   - The arithmetic assignment operators, +=, -=, *=, /=, and %=, which are the combinations of the arithmetic operators with the assignment operator.
+   - The unary minus operator (-), which returns the negation of a numeric value.
+   - The two versions of the increment operator, ++. You know that in ++x, the ++ operator is called the pre-increment operator; and in x++, ++ is the post-increment operator.