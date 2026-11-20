```
else {
    return fibonacci(n - 1) + fibonacci(n - 2);
}
}
// display fibonacci calculation result and total calculation time
private static void displayResult(
    int n, long value, TimeData timeData) {

    System.out.printf("%n fibonacci(%d) = %d%n", n, value);
    System.out.printf(
        " Calculation time for fibonacci(%d) = %.3f seconds%n",
        n, timeData.timeInSeconds());
}
// display fibonacci calculation result and total calculation time
private static double calculateTime(
    TimeData result1, TimeData result2) {

    TimeData bothThreads = new TimeData();

    // determine earlier start time
    bothThreads.start = result1.start.compareTo(result2.start) < 0 ?
        result1.start : result2.start;

    // determine later end time
    bothThreads.end = result1.end.compareTo(result2.end) > 0 ?
        result1.end : result2.end;

    return bothThreads.timeInSeconds();
}
```

> Synchronous Long Running Calculations
> Calculating fibonacci(45)
> Fibonacci(45) = 1134903170
> Calculation time for fibonacci(45) = 4.395 seconds
> Calculating fibonacci(44)
> Fibonacci(44) = 701408733
> Calculation time for fibonacci(44) = 2.722 seconds
> Total calculation time = 7.122 seconds
> 
> Asynchronous Long Running Calculations
> Calculating fibonacci(45)
> Calculating fibonacci(44)
> Fibonacci(44) = 701408733
> Calculation time for fibonacci(44) = 2.707 seconds
> Fibonacci(45) = 1134903170
> Calculation time for fibonacci(45) = 4.403 seconds
> Total calculation time = 4.403 seconds
> 
> Synchronous calculations took 62% more time than the asynchronous ones