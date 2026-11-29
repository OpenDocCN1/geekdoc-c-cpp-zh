"handwritten code" (§23.2.2).

# 3.4.2 Function Templates

Templates have many more uses than simply parameterizing a container with an element type. In particular, they are extensively used for parameterization of both types and algorithms in the standard library (§4.4.5, §4.5.5). For example, we can write a function that calculates the sum of the element values of any container like this:

80

# A Tour of C++: Abstraction Mechanisms

# Chapter 3

```
template<typename Container, typename Value>
Value sum(const Container& c, Value v)
{
for (auto x : c)
v+=x;
return v;
}
```

The Value template argument and the function argument v are there to allow the caller to specify the type and initial value of the accumulator (the variable in which to accumulate the sum): void user(Vector<int>& vi, std::list<double>& ld, std::vector<complex<double>>& vc)

```
{
int x = sum(vi,0);
```