# Input-Output :

```
rc1 = 5.0897, 4.071 .
pc1 = 6.517522, 0.67465

pc2 = 6, 0.785398
rc2 = 4.242641, 4.24264
```

# Explanation

In Program 15.16, the following constructor in the polar class converts from rect to polar and enables us to use the statement p = r; where p is an object of polar type and r, an object of rect type.

```
polar(rect p)
{
    float sqr_x, sqr_y;

    sqr_x = p.get_x() * p.get_x() ;
    sqr_y = p.get_y() * p.get_y() ;

    r = sqrt(sqr_x + sqr_y) ;
    a = atan(p.get_y() / p.get_x()) ;
}
```

Note that the conversion function is defined in the destination class.

The following function converts from polar to rect type and enables us to use the statement r = p; where r is an object of rect type and p, an object of polar type.

```
operator rect()
{
    float x, y;

    x = r * cos(a);
    y = r * sin(a);
    return (rect(x, y));
}
```

Note that the conversion function is defined in the source class.

# 15.12 Some Guidelines

Operator overloading enables us to invent a new language itself by permitting the usage of the operators with user-defined types. The program listings with the operators overloaded are no doubt more intuitive and readable. If not used in a proper manner, the programs may turn out to be obscure and hard to understand. Here are some guidelines to be followed.

Use similar meanings: While overloading an operator it is important to keep in mind that the overloaded operator does the same operation that is similar to that performed on basic types. We could overload + operator to perform subtraction operation on the derived types. But it would hardly make the program listing more comprehensible.