+   c. TermAccount.term
+   d. savings_account.initial1
+   e. account.initial2
+   f. account

2. Consider the following type definition:

```
struct ShoeType
{
   char style;
   double price;
};
```

Given this structure type definition, what will be the output produced by the following code?

```
ShoeType shoe1, shoe2;
shoe1.style = 'A';
shoe1.price = 9.99;
cout << shoe1.style << " $" << shoe1.price << endl;
shoe2 = shoe1;
shoe2.price = shoe2.price/9;
cout << shoe2.style << " $" << shoe2.price << endl;
```

3. What is the error in the following structure definition? What is the message your compiler gives for this error? State what the error is, in your own words.

```
struct Stuff
{
   int b;
   int c;
}
int main( )
{
   Stuff x;
   //other code
}
```

4. Given the following struct definition:

```
struct A
{
   int member_b;
   int member_c;
};
```