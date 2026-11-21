file has some weights followed by a –99 and then more weights, all on the same line. The only data values that we are interested in, however, are those before –99. The –99 is an example of a *sentinel*, which is a marker in between data sets.

The algorithm for the script is:

+   - read the data from the file into a vector
+   - create a new vector variable *newvec* that only has the data values up to but not including the –99
+   - plot the new vector values, using black circles.

For example, if the file contains the following:

```
3.1 11 5.2 8.9 -99 4.4 62
```

the plot produced would look like Figure 5.2.

For simplicity, we will assume that the file format is as specified. Using load will create a vector with the name *expd*, which contains the values from the file.

# THE PROGRAMMING CONCEPT

Using the programming method, we would loop through the vector until the –99 is found, creating the new vector by storing each element from *expd* in the vector *newvec*.

```
findvalwhile.m
% Reads data from a file, but only plots the numbers
% up to a flag of -99. Uses a while loop.
load expd.dat
i = 1;
while expd(i) ~= -99
    newvec(i) = expd(i);
    i = i + 1;
end
plot(newvec,'ko')
xlabel('Reading #')
ylabel('Weight(pounds)')
title('First Data Set')
```

Note that this extends the vector *newvec* every time the action of the loop is executed.