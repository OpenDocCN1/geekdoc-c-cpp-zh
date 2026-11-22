```
p.get_nr();
p.display_npr();

return 0;
}
```

# *Input-Output:*

```
Enter the values of n and r
4
3
npr = 24
```

# *Explanation*

In Program 13.22, the class permutation is defined with two member data n and r of int type. The member function get_nr() is to accept the values of the member data. The private member functions n_fact() and nr_fact() are to find the factorials of n and n – r respectively. The member function display_npr() is to display the value of nPr, number of permutations of r elements out of n elements. It is important to note that both the member functions n_fact() and nr_fact() are private members of the class and they are invoked in the other member function display_npr() of the class.

Since the member functions n_fact() and nr_fact() are not required to be called outside the class, they are made private members. This program has thus not only illustrated the fact that we can have member functions under private section but the fact that one member function can be called by another member function.

# ## 13.16 Local Classes

So far we have defined classes outside of functions. Such classes may be called global classes since the objects of the classes’ type can be declared any where after their definition. The C++ language also supports defining classes within the body of functions. Such classes are called local classes. The local classes have scope only within their enclosing functions, i.e. the objects of these classes may be declared only within the body of the functions.

```
class A
{
};

type function(formal_arguments)
{
 class B
 {
 };
 B b;
}
```

Here, the class A is defined outside of any function and its objects can be declared anywhere after its definition. The class B is defined within the body of a function and therefore it becomes local to its enclosing function and the objects of class B type can be declared only within the function.