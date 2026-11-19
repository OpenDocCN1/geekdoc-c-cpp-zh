
res1: Double = 2.7755575615628914E-17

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

```
def linearSearch(a:Array[Double],value:Double):Int = {
  var i=0
  while(i < a.length && (a(i)-value).abs > 1e-8*value.abs) {
    i+=1
  }
  if(i > a.length) -1 else i
}
```

The second half of the condition in the while loop is performing the critical check. It takes the absolute value of the difference between the value in the Array and the value we are looking for. It compares to see if that is bigger than our approximate value for the square root of ε times the value we are looking for. You can not simply compare to 1e-8 because if both value and a(i) have a magnitude much smaller than unity, such a comparison could be erroneous. For example, imagine if the values were positions of atoms in an object measured in meters. A separation of 10^-8 meters apart would likely be quite significant.

## 13.3 Performance and Timing

This chapter has introduced a number of different sorting and searching algorithms. We have discussed the performance of these algorithms in terms of order. This tells us how they scale as the number of inputs is changed and quite often this is all you really care about. You might not know or care about details of the hardware or the data sets you will be running on, or you know that such details will change over time. There are times though when you really do care exactly how fast an algorithm is on a particular machine and you need to compare it to other similar algorithms on that same machine. When you do this, you need to do timing tests on the algorithm.

There are a number of different ways to get timing information on a program. Linux has a command called time that will let you know how much time a program consumes when it is running. For some applications this is ideal. However, for our purposes we only want to measure how long a particular part of the program takes. We do not want to measure the time taken to start things up or to initialize the Array. We only want to measure the time spent starting the Array. You can get very detailed information like this from a PROFILER,8 but that is overkill for what we want to do. For our purposes, we just need the ability to determine a start time and a stop time and take the difference between the two. We can do this by calling System.nanoTime(). This is a call to the Java libraries that returns a Long measuring the current time in nanoseconds.9

Another thing that we want to do to make the tests even is sort the same numbers for each sort. To make this happen, we really need to sort a copy of the Array and keep the original so that we can make other copies of it. We need to do this for each of the sorts so it is nice to put the code into a function that we can easily call with different sorts. To make it work with different sorts, we need to pass in the sort function as an argument. The following function does this for us.

```
def timeFunc(sortFunc: (Array[Double]) => Unit, a: Array[Double]) {
    val copy = Array.tabulate(a.length)(i => a(i))
    val start = System.nanoTime()
    sortFunc(copy)
    val end = System.nanoTime()
    println("Time: *" + (end - start) / 1e9)
    assert(isSorted(copy))
}
```

The print statement divides the time difference by 1e9. This gives us back a value in seconds instead of nanoseconds, which is much easier for us to read and deal with. We can invoke this by putting the following code at the end of our script.

```
args(1) match {
    case "bubble" => timeFunc(bubbleSort, nums)
    case "flagged" => timeFunc(flaggedBubbleSort, nums)
    case "min" => timeFunc(minSort, nums)
    case "insert" => timeFunc(insertionSort, nums)
    case "shell" => timeFunc(shellSort, nums)
}
```

Before you use this, you will need to make sure you take out the calls that do the rendering as the renders intentionally slow things down so you can see what they are doing.

If you play around with this some you will notice a few things. First, you have to get up to at least 10000 numbers in the Array before the timing means much. If the Array is too small, the sort will be so fast that the resolution of the machine's clock will become a problem. Second, the amount of time spent doing the sort can vary on different invocations. For this reason, any true attempt to measure performance will run the code multiple times and take an average of the different values.

## 13.4 Classifying Bugs

By this point you have certainly learned that simply writing your code does not mean that it is correct and that it will work. Errors in programs are commonly referred to as bugs. The term bug is historical in origin because one of the first ones was a moth. The earliest computers were huge. They took up rooms the size of gymnasiums. An early malfunction in one turned out to be a moth that had flown in and was causing a short circuit.

While the term "bug" has stuck around, the implications of this term no longer fit. The term and its history imply that it is something beyond the control of the programmer that just put itself into the code and now the programmer has to search for it. In reality, virtually all modern bugs are really mistakes on the part of the programmer. They are things that the programmer put into the code and now the programmer needs to correct.
Not all bugs are the same. There are three fundamentally different types of errors.

- 1. SYNTAX ERROR – Error in the structure of the code that is found by the compiler.

- 2. RUNTIME ERROR – Error that causes the program to crash while running.

- 3. LOGIC ERROR – Error that does not crash the code, but causes it to produce the wrong answer.
