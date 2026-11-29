
### Section 40.6.2 inner_product()

As usual, only the beginning of the second input sequence is passed as an argument. The second input sequence is assumed to be at least as long as the first.

The key operation in multiplying a Matrix by a valarray is an inner_product: valarray<double> operator*(const Matrix& m, valarray<double>& v)

```
{
valarray<double> res(m.dim2());
for (size_t i = 0; i<m.dim2(); i++) {
auto& ri = m.row(i);
res[i] = inner_product(ri.begin(),ri.end(),&v[0],double(0));
}
return res;
}
```

valarray<double> operator*(valarray<double>& v, const Matrix& m)

```
{
valarray<double> res(m.dim1());
for (size_t i = 0; i<m.dim1(); i++) {
auto& ci = m.column(i);
res[i] = inner_product(ci.begin(),ci.end(),&v[0],double(0));
}
return res;
}
```

Some forms of inner_product are referred to as “dot product.”

### 40.6.3 partial_sum() and adjacent_difference()

The partial_sum() and adjacent_difference() algorithms are inverses of each other and deal with the notion of incremental change.

Given a sequence a, b, c, d, etc., adjacent_difference() produces a, b–a, c–b, d–c, etc.

Consider a vector of temperature readings. We could transform it into a vector of temperature changes like this:

```
vector<double> temps;
void f()
{
adjacent_difference(temps.begin(),temps.end(),temps.begin());
}
```

For example, 17, 19, 20, 20, 17 turns into 17, 2, 1, 0, –3.

Conversely, partial_sum() allows us to compute the end result of a set of incremental changes:

```
template<typename In, typename Out, typename BinOp>
Out partial_sum(In first, In last, Out res, BinOp op)
```

```
{
if (first==last) return res;
*res = *first;
T val = *first;
while (++first != last) {
val = op(val, *first);
*++res = val;
}
return ++res;
}
```

```
template<typename In, typename Out>
Out partial_sum(In first, In last, Out res)
{
return partial_sum(first,last,res,plus); // use std::plus (§33.4)
}
```

Given a sequence a, b, c, d, etc., partial_sum() produces a, a+b, a+b+c, a+b+c+d, etc. For example:

```
void f() {
partial_sum(temps.begin(),temps.end(),temps.begin());
}
```

Note the way partial_sum() increments res before assigning a new value through it. This allows res to be the same sequence as the input; adjacent_difference() behaves similarly. Thus, partial_sum(v.begin(),v.end(),v.begin()); turns the sequence a, b, c, d into a, a+b, a+b+c, a+b+c+d, and adjacent_difference(v.begin(),v.end(),v.begin()); reproduces the original value. Thus, partial_sum() turns 17 2, 1, 0, -3 back into 17, 19, 20, 20, 17.

For people who think of temperature differences as a boring detail of meteorology or science lab experiments, I note that analyzing changes in stock prices or sea levels involves exactly the same two operations. These operations are useful for analyzing any series of changes.

### 40.6.4 iota()

A call iota(b,e,n) assigns n+i to the ith element of [b:e). For example:

```
vector<int> v(5);
iota(v.begin(),v.end(),50);
vector<int> v2 {50,51,52,53,54};
if (v!=v2)
error("complain to your library vendor");
```

The name iota is the Latin spelling of the Greek letter ι, which was used for that function in APL.

Do not confuse iota() with the non-standard, but not uncommon, itoa() (int-to-alpha; §12.2.4).

### 40.7 Random Numbers

Random numbers are essential to many applications, such as simulations, games, sampling-based algorithms, cryptography, and testing. For example, we might want to choose the TCP/IP address for a router simulation, decide whether a monster should attack or scratch its head, or generate a set of values for testing a square root function. In <random>, the standard library defines facilities for generating (pseudo-)random numbers. These random numbers are sequences of values produced according to mathematical formulas, rather than unguessable (“truly random”) numbers that could be obtained from a physical process, such as radioactive decay or solar radiation. If the implementation has such a truly random device, it will be represented as a random_device (§40.7.1).

Four kinds of entities are provided:

- A uniform random number generator is a function object returning unsigned integer values such that each value in the range of possible results has (ideally) equal probability of being returned.
- A random number engine (an engine) is a uniform random number generator that can be created with a default state E{} or with a state determined by a seed E{s}.
- A random number engine adaptor (an adaptor) is a random number engine that takes values produced by some other random number engine and applies an algorithm to those values in order to deliver a sequence of values with different randomness properties.
- A random number distribution (a distribution) is a function object returning values that are distributed according to an associated mathematical probability density function p(z) or according to an associated discrete probability function P(zi).

For details see §iso.26.5.1.

In simpler terms, the users’ terms, a random number generator is an engine plus a distribution.

The engine produces a uniformly distributed sequence of values, and the distribution bends those into the desired shape (distribution). That is, if you take lots of numbers from a random number generator and draw them, you should get a reasonably smooth graph of their distribution. For example, binding a normal_distribution to the default_random_engine gives me a random number generator that produces a normal distribution:

```
auto gen = bind(normal_distribution<double>
{15.4,0},default_random_engine{}); for (int i=0; i<500; ++i) cout <<
gen();
```

The standard-library function bind() makes a function object that will invoke its first argument given its second argument (§33.5.1).

Using ASCII graphics (§5.6.3), I got:

```
3
**
4
*
5
******
6
****
7
****
8
********
9
****************
10
********************************************************
11
********************************************************************************
12
****************************************
13
********************************************************************************
14
********************************************************************************
15
********************************************************************************
16
******************************************
17
********************************************************************************
18
************************************************************
19
********************************************************
20
**************
21
**********
22
**********
23
*******
24
*****
25
****
26
*
27
*
```

Most of the time, most programmers just need a simple uniform distribution of integers or floating-point numbers in a given range. For example:

```
void test()
{
Rand_int ri {10,20};
// uniform distribution of ints in [10:20)
Rand_double rd {0,0.5}; // uniform distribution of doubles in [0:0.5)
for (int i=0; i<100; ++i)
cout << ri() << ' ';
for (int i=0; i<100; ++i)
cout << rd() << ' ';
}
```

Unfortunately, Rand_int and Rand_double are not standard classes, but they are easy to build:

```
class Rand_int {
Rand_int(int lo, int hi) : p{lo,hi} { }
// store the parameters
int operator()() const { return r(); }
private:
uniform_int_distribution<>::param_type p;
auto r = bind(uniform_int_distribution<>{p},default_random_engine{});
};
```

I store the parameters using the distribution's standard param_type alias (§40.7.3) so that I can use auto to avoid having to name the result of the bind().

Just for variation, I use a different technique for Rand_double:

```
class Rand_double {
public:
Rand_double(double low, double high)
:r(bind(uniform_real_distribution<>
(low,high),default_random_engine()))) { }

double operator()() { return r(); }

private:

function<double()> r;

};
```

One important use of random numbers is for sampling algorithms. In such algorithms we need to choose a *sample* of some size from a much larger *population*. Here is algorithm R (the simplest algorithm) from a famous old paper [Vitter,1985]:

```
template<typename Iter, typename Size, typename Out, typename Gen> Out random_sample(Iter first, Iter last, Out result, Size n, Gen& gen)

{

using Dist = uniform_int_distribution<Size>;

using Param = typename Dist::param_type;

// Fill the reservoir and advance first:

copy(first,n,result);

advance(first,n);
```
