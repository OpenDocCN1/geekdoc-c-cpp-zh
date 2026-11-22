without any arguments and a constructor with one argument, which are used to initialize the member data of the class. The class gama is derived from both the classes alpha and beta. It also has its own member data k of int type and four constructors with different number of arguments. The constructor without any argument in the gama class sets the value zero to its member data k. The constructor with one argument sets the value of the argument to the member data. Note the definition of the constructor with two arguments which appears as:

```
gamma(int q, int r) : beta(q)
{
    k = r;
}
```

Observe the header of the constructor. It starts with the name of the constructor followed by two formal arguments q and r enclosed within a pair of parentheses as usual, which is then followed by a colon and the call to beta constructor with one argument with q as the actual argument. During the course of the execution of the gama class constructor, the beta class constructor gets executed first assigning q to j and then the beta class constructor execution continues assigning r to the member data k.
Similarly, the constructor with three arguments p, q and r of int type in the gama class calls beta class constructor with one argument and the alpha constructor with one argument first with the actual arguments p and q respectively before setting the value r to its own member data k. Note the definition of the constructor with two arguments which appears as:

```
gamma(int p, int q, int r) : alpha(p), beta(q)
{
    k = r;
}
```

In the main(), g1 is declared to be an object with no initial values. During the process of creation of the object, the default constructor in alpha class gets executed assigning zero to i ; then the default constructor in beta class gets executed assigning zero to j; then the default constructor in gama class gets executed assigning zero to k as well. It can be verified by the output of the function call g1.display();

g2 is declared to be an object with one initial value 10. During the process of creation of the object, the default constructor in alpha class gets executed assigning zero to i ; then the default constructor in beta class gets executed assigning zero to j; then the constructor with one argument in gama class gets executed assigning 10 to k. It can be verified by the output of the function call g2.display();

g3 is declared to be an object with two initial values 20 and 30. During the process of creation of the object, the default constructor in alpha class gets executed assigning to i ; then the constructor with two arguments in gama class gets executed; in the process, the constructor with one argument in beta class gets executed assigning 20 to j; then the gama class constructor assigns 30 to k. It can be verified by the output of the function call g3.display();

g4 is declared to be an object with three initial values 40, 50 and 60. During the process of creation of the object, the constructor with three arguments in gama class gets executed; in the process of its execution, the constructor with one argument in alpha class gets executed assigning 40 to i ; then the constructor with one argument in beta class gets executed assigning 50 to j; then the gama class constructor continues its execution assigning 60 to k. It can be verified by the output of the function call g4.display();