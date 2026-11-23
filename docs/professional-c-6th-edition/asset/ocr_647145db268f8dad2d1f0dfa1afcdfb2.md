NOTE At the time of this writing, GCC does not yet have full support for C++ modules. Once GCC fully supports modules, check its documentation to learn how to compile and work with modules. Additionally, at this moment, you have to specify -std=c++2b to enable C++23 features. This will change in the future to -std=c++23. Check the documentation.

+   2. Run your program. This should generate a file called gmon.out in the working directory. Be patient when you run the program because this first version is slow.

+   3. Run the gprof command. This first step enables you to analyze the gmon.out profiling information and produce a (somewhat) readable report. gprof outputs to standard out, so you should redirect the output to a file: > gprof namedb gmon.out > gprof_analysis.out

Now you can analyze the data. Unfortunately, the output file is somewhat cryptic and intimidating, so it takes a little while to learn how to interpret it. gprof provides two separate sets of information. The first set summarizes the amount of time spent executing each function in the program. The second and more useful set summarizes the amount of time spent executing each function and its descendants; this set is also called a call graph. Here is some of the output from the gprof_analysis.out file, edited to make it more readable. Note that the numbers will be different on your machine.

```
index %time self children called name
[1] 100.0 0.00 14.06 main [1]
0.00 14.00 1/1 NameDB::NameDB [2]
0.00 0.04 3/3 NameDB::getNameRank [25]
0.00 0.01 1/1 NameDB::~NameDB [28]
```

The following list explains the different columns:

+   > index: An index to be able to refer to this entry in the call graph.

+   > %time: The percentage of the total execution time of the program required by this function and its descendants.

+   > self: How many seconds the function itself was executing.

+   > children: How many seconds the descendants of this function were executing.

+   > called: How often this function was called.

+   > name: The name of the function. If the name of the function is followed by a number between square brackets, that number refers to another index in the call graph.

The preceding extract tells you that main() and its descendants took 100 percent of the total execution time of the program, for a total of 14.06 seconds. The second line shows that the NameDB constructor took 14.00 seconds of the total 14.06 seconds. So, it's immediately clear where the performance issue is situated. To track down which part of the constructor is taking that long, you need