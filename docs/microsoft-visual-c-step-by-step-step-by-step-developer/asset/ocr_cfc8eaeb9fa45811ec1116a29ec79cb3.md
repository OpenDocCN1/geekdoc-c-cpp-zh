+   7. After the third // TODO: comment in the Test1 method, add the following statement shown in bold:

```
```
// TODO: Display the results
Console.WriteLine($"There are {numbersOver100.Count} numbers over 100");
```
```

+   8. On the Debug menu, select Start Without Debugging. Note the time it takes to run Test 1 and the number of items in the array that are greater than 100.

+   9. Run the application several times and calculate an average of the time. Verify that the number of items greater than 100 is the same each time. (The application uses the same random number seed each time it runs to ensure the repeatability of the tests.) Return to Visual Studio when you've finished.

+   10. The logic that selects each item returned by the LINQ query is independent of the selection logic for all the other items, so this query is an ideal candidate for partitioning. Modify the statement that defines the LINQ query, and specify the AsParallel<T> extension method to the numbers array, as shown here in bold:

```
```
var over100 = from n in numbers.AsParallel()
where Test1.True(n > 100)
select n;
```
```

> > **Note** If the selection logic or calculations require access to shared data, you must synchronize the tasks that run in parallel. Otherwise, the results might be unpredictable. However, synchronization can impose an overhead and might negate the benefits of parallelizing the query.

+   11. On the Debug menu, select Start Without Debugging. Verify that the number of items reported by Test1 is the same as before but that the time taken to perform the test has decreased significantly. Run the test several times and take an average of the duration required for the test.

If you're running on a dual-core processor or a twin-processor computer, you should see the time reduced by 40 to 45 percent. If you have more processor cores, the decrease should be even more dramatic. On my quad-core machine, the processing time dropped from 9.5 seconds to 3.3 seconds.

+   12. Close the application and return to Visual Studio.

The preceding exercise shows the performance improvement you can attain by making a small change to a LINQ query. However, keep in mind that you would see results such as this only if the calculations performed by the query take some time. I cheated a little by spinning the processor. Without this overhead, the parallel version of the query is actually slower than the serial version. In the next exercise, you'll see a LINQ query that joins two arrays in memory. This time, the exercise uses more realistic data volumes, so there's no need to slow down the query artificially.