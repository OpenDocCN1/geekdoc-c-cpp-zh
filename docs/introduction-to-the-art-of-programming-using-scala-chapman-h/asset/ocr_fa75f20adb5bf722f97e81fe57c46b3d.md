```
res1: Double = 2.7755575615628914E-17
```

This is an extremely small number, but it is not zero and because it is not zero, the two are not equal.

This is a well-known challenge with floating point numbers and people who do numeric work have learned not to do checks for equality on them as the results are generally unpredictable because of the rounding that is part of even the simplest arithmetic. For our discussion, what we have seen is evidence that using == in a search algorithm on the Double type is likely to produce unexpected results. So the next question is, how do we get around that.

The basic idea behind the solution is that we generally consider floating point numbers to be equivalent as long as they are close enough to one another. So how close is close enough? That depends on whether you are working with single or double precision numbers. In math the Greek symbol ε, epsilon, is typically used to represent a vanishingly small value. In computer numerics it is used to describe the smallest value that you can add to one and still get a number greater than one. If you go smaller than ε, the value will be rounded off in the sum and all you will get back is one. Here is code that declares and calculates this for both the Double and Float types.

```
scala> val doubleEpsilon = {
  |   var eps=1.0
  |   while(1.0+eps > 1.0) eps*=0.5
  |   eps*2.0
  | }
```

```
doubleEpsilon: Double = 2.220446049250313E-16
```

```
scala> val floatEpsilon = {
  |   var eps=1.0f
  |   while(1.0f+eps > 1.0f) eps*=0.5f
  |   eps*2.0
  | }
```

```
floatEpsilon: Double = 1.1920928955078125E-7
```

Any single operation can be expected to have errors on the order of ε. When you string many operations together the error grows. As such, it is standard practice to consider two values equal if the relative error is less than the square root of ε. This means you only trust half the bits of precision in the number. As such, the following values are what you really find important.

```
scala> val sqrtDoubleEpsilon=math.sqrt(doubleEpsilon)
sqrtDoubleEpsilon: Double = 1.4901161193847656E-8
```

```
scala> val sqrtFloatEpsilon=math.sqrt(floatEpsilon)
sqrtFloatEpsilon: Double = 3.4526698300124933E-4
```

For simple order of magnitude purposes, you might remember that for Double this is about 10^-8 and for a Float it is 10^-4. We will use this approximate value in the code that follows.

So how could we modify our searches to work with the Double type? We simply need to replace the check for equality with a check of the relative difference between the two. For the linear search that would look like the following.