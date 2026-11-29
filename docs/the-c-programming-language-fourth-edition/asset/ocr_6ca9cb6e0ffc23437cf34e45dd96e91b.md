The target functions are provided for the rare cases where someone wants to examine a function, rather than simply call it as usually intended.

The standard-library function is a type that can hold any object you can invoke using the call operator () (§2.2.1, §3.4.3, §11.4, §19.2.2). That is, an object of type function is a function object.

For example:

```
int round(double x) { return static_cast<double>(floor(x+0.5)); }
// conventional 4/5 rounding
function<int(double)> f; // f can hold anything that can be called with a
double and return an int enum class Round_style { truncate, round };
struct Round {
// function object carrying a state
Round_style s;
Round(Round_style ss) :s(ss) {}
int operator()(double x) const { return (s==Round_style::round) ?
(x+0.5) : x; };
};
```

# Section 33.5.3

# function