of the inverse of the size. In that case, you would want to use accumulate() to calculate the product instead of the sum. You could write it like this:

```
#include <numeric>
#include <vector>
#include <cmath>
using namespace std;
int product(int num1, int num2)
{
    return num1 * num2;
}
double geometricMean(const vector<int>& nums)
{
    double mult = accumulate(nums.begin(), nums.end(), 1, product);
    return pow(mult, 1.0 / nums.size());
}
```

Code snippet from AlgorithmOverview\Accumulate.cpp

Note that the product() function is passed as a callback to accumulate() and that the initial value for the accumulation is 1 (the identity for multiplication) instead of 0.

To give you a second teaser about the power of C++11 lambda expressions, the geometricMean() function could be written as follows, without using the product() function:

```
double geometricMeanLambda(const vector<int>& nums)
{
    double mult = accumulate(nums.begin(), nums.end(), 1,
                            [](int num1, int num2){ return num1 * num2; });
    return pow(mult, 1.0 / nums.size());
}
```

Code snippet from AlgorithmOverview\Accumulate.cpp

Later in this chapter you learn how to use accumulate() in the geometricMean() function without writing a function callback or lambda expression.

# C++11 Move Semantics with Algorithms

Just like STL containers, STL algorithms are also optimized to use C++11 move semantics at appropriate times. This can greatly speed up certain algorithms, for example sort(). For this reason, it is highly recommended that you implement move semantics in your custom element classes that you want to store in containers. Move semantics can be added to any class by implementing a move constructor and a move assignment operator. Consult the “Move Semantics” section in Chapter 9 for details on how to add move semantics to your classes.