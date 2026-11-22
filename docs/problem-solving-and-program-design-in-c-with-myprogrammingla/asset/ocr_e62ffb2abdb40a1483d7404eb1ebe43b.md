8. If the value of n is 4 and m is 5, is the value of the following expression 21? ++(n * m) Explain your answer.

9. What are the values of x, y, and z after execution of this three-statement fragment?

m: 9
n: 6

x = m - - + - -n;
y = + +m - n++;
z = m++ + n--;

10. What are the values of p, q, and r after execution of this three-statement fragment?

p: 7
q: 9
r: 4

p += q * r;
q -= r + 5;
r /= p * r;

```
printf("%s\nEnter a positive integer> ");
scanf("%d", &num);
while (num > 0) {
    if (num % 2 == 0)
        printf("%d\t", num);
    num--;
} printf("\n");
```

# Answers to Quick-Check Exercises

+   1. sentinel
+   2. false
+   3. false
+   4. scanf
+   5. false
+   6. 45
+   7. a. 9 + 8 + 7 + 6 + 5 + 4 + 3 + 2 + 1 = 45
+      b. 10
+      c. 4
+   8. No. The expression is illegal. The increment operator cannot be applied to an expression such as (n * m).
+   9. x = 14, y = 4, z = 15
+   10. p = 43, q = 0 , r = 0