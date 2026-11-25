```
```cpp
#include <iostream>
#include <boost/function.hpp>

void calculate_and_print(boost::function<double (int x,int y)> g)
{
  std::cout << "Result: " << g(2,3) << std::endl;
}

double divide(int a,int b)
{
  return ((double)a)/b;
}

class multiply {
public:
  double operator()(int a,int b) { return a*b; };
};

int main(int argc,char* argv[])
{
  boost::function<double (int x,int y)> f;
  f = divide;
  calculate_and_print(f);
  f = multiply();
  calculate_and_print(f);
}
```
```

# Listing 2.9: boost::function usage example

In order to associate a Boost functor with data, it must be “bound” to a particular instance of a class. This can be achieved with the help of boost::bind and boost::mem_fn, respectively defined in the header files <boost/bind.hpp> and <boost/mem_fn.hpp>. Consider the toy example in Listing 2.10. The function boost::mem_fn is applied to a pointer to a member function (in this case operator() ) to obtain a function object suitable for use with boost::bind.11 This function object takes one more argument than the member function that it represents: Its first argument is a pointer to an instance of the class multiply, and its second argument is the original argument of the member operator() () — consequently, boost::mem_fn applied to a member function with two arguments would return a function object taking three arguments, and so on. Invoking boost::bind in Listing 2.10 then binds the first argument to a pointer to an instance of multiply (mult) and the placeholder _1 leaves the second argument open — it becomes the first and only argument of the functor f.

11 The function object returned by boost::mem_fn is compatible with most situations in the STL and in Boost where such objects are required, for example in the std::for_each algorithm.