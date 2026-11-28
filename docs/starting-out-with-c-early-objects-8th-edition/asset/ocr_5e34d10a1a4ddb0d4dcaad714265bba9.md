```
int k = 4;
int m = 20;
const int *pToC;
```

We may then make the pointer pToC point to different integer variables, as in

```
pToC = &k;
cout << *pToC; // prints 4
pToC = &m;
cout << *pToC; // prints 20
```

but we cannot use pToC to change whatever variable pToC points to. For example, the code

```
*pToC = 23;
```

is illegal. Moreover, you cannot assign the value of a pointer to a constant to another pointer that is not itself a pointer to a constant, because the constant might then be changed through the second pointer:

```
int *p1;       // not a pointer to constant
p1 = pToC;     // error!!
```

For the same reason, a pointer to a constant can only be passed to a function if the corresponding formal parameter is a pointer to a constant. Thus, with the function definition

```
void print(int *p)
{
    cout << *p;
}
```

the call

```
print(pToC);
```

would be illegal. Such a call, however, would be all right if the function were modified to take a parameter that is a pointer to a constant. Thus, in the presence of

```
void constPrint(const int *p)
{
    cout << *p;
}
```

the call

```
constPrint(pToC);
```

would be allowed.

We have purposely kept these examples simple. In real programs, the pointer to a constant might be returned by a member function of a class, and point to a member of the class that needs to be protected from modification. This pointer might need to be passed to a function such as print above which perhaps through poor planning was not written to take a pointer to a constant. In this case, the compiler can be persuaded to accept the call by “casting away” the “constness” of the pointer using a const_cast:

```
print( const_cast< int * >(pToC) );
```