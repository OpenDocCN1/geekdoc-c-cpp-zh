EXPLANATION : We have studied that statement demo d2=d1 calls copy constructor. Here in the program there is no copy constructor. Compiler provides its default copy constructor for the above operator demo d2=d1. You can also check the output of the program that overloaded that overloaded assignment operator function is not called.
Now add a copy constructor in the program as :

```
demo (demo d1)
{
 num = d.num;
 cout << "hello" << endl;
}
```

And run the program again, this time our own constructor is called. The output will be :

```
hello
num= 20
num= 20
```

Now change the `demo d2=d1;` into `demo d2; d2=d1;` this time `d2=d1` will call the overloaded operator function as `d1.operator = (d2)` . Now if you remove overloaded operator = function, for carrying out `d1=d1` compiler simply copies member by member from `d1` to `d2` without calling copy constructor.

# 8.4 OVERLOADING UNARY OPERATORS

Similar to overloading binary operator we can overload unary -, pre and post ++, pre and post – and unary +. In case of overloading binary operators using member function of class left operand is responsible for calling the operator function and right operand was send as argument. In case of unary operator only one operand is there and this operand itself calls the overloaded operator function. Nothing is send as argument to the function. Its general syntax is (defined with the class).

```
return_type operator op ()
{
 // function code;
}
```

For example, overloading unary – we will be writing.

```
demo operator - ()
{
 demo temp;
 temp.num = -num;
 return temp;
}
```