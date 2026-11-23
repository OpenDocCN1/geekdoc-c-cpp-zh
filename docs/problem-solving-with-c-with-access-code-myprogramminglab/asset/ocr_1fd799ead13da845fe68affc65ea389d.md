In this case the :: means that we are defining the function advance for the class DigitalTime, as opposed to any other function named advance in any other class. Similarly,

```
using ns1::fun1;
```

means we are using the function named fun1 as defined in the namespace ns1, as opposed to any other definition of fun1 in any other namespace.

Now suppose that you intend to use the name fun1 as defined in the namespace ns1, but you intend to use it only one time (or a small number of times). You can then name the function (or other item) using the name of the namespace and the scope resolution operator as in the following:

```
ns1::fun1();
```

This form is often used when specifying a parameter type. For example, consider

```
int get_number(std::istream input_stream)
```

```
...
```

In the function get_number, the parameter input_stream is of type istream, where istream is defined as in the std namespace. If this use of the type name istream is the only name you need from the std namespace (or if all the names you need are similarly qualified with std::), then you do not need

```
using namespace std;
```

# A Subtle Point About Namespaces (Optional)

There are two differences between a using declaration, such as

```
using std::cout;
```

and a using directive, such as

```
using namespace std;
```

The differences are as follows:

+   1. A using declaration (like using std::cout;) makes only one name in the namespace available to your code, while a using directive (like using namespace std;) makes all the names in a namespace available.

+   2. A using declaration introduces a name (like cout) into your code so that no other use of the name can be made. However, a using directive only potentially introduces the names in the namespace.

Point 1 is pretty obvious. Point 2 has some subtleties. For example, suppose the namespaces ns1 and ns2 both provide definitions for my_function but have no other name conflicts. Then the following will produce no problems: