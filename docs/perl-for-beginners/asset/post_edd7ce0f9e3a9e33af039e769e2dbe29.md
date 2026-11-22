
we seem to be asking Perl to print an individual (scalar) value, but Perl will not interpret the request that way; Perl will understand us as asking it to print a list that happens to be one element long.

In this latter case the difference is perhaps academic. So long as Perl actually prints out 100 as expected, why should we care whether it “thinks” it is printing out a list of one element or an individual item? Going in the other direction, though, it can be tricky to know how Perl will interpret a non-scalar item that it encounters in a scalar context. You just have to learn that, for instance, what an array gives in a scalar context is its size – you could not reliably predict this from more general features of the Perl language.23

Consequently, at the elementary level we are concerned with in this textbook, we shall not make much use of the ability to change the usual meanings of expressions by putting them into unusual contexts. But this is one of those features that is used so heavily, by people who are proficient in Perl, that beginners might be confused if we did not even mention it here. And the specific example of putting an array name into scalar context to find its size is so useful that even beginners need to know about it. If we want a scalar variable $N_counties to contain the number of counties in the array @countyPops, we might have expected that Perl would have a built-in function with a name such as size() that would take an array as argument and return the number of elements it contains. There is in fact no function size(); the nearest equivalent is the function scalar(), which gives whatever value its argument gives in a scalar context – so that, if the argument is an array, scalar() gives its size. We can assign $N_counties a value by writing:

```
$N_counties = scalar(@countyPops);
```

But for that matter, we can achieve the same result by writing simply:

```
$N_counties = @countyPops;
```

- assignment to a scalar variable is a “scalar context”, so @countyPops will yield its size.

The point about how Perl interprets an array in a scalar context arose because we wanted to find some way of specifying the number of elements in the @countyPops array, in order to allow a for loop to work through the array and stop when it reached the end. This made a convenient introduction to the issue of finding the size of an array, which is something we often need to do. But, before moving on, we should note that there is a more direct method of working through the elements of an array, which bypasses the array-size issue because it dispenses with the need for a named index variable such as $j. Rather than using for, to work through each of the entries in an array we can use a special-purpose keyword foreach, which is relevant only to arrays.

Suppose we want to calculate the total national population, by adding together the populations of each of the counties (again, by adding code to the program which began with code-chunk (13)). We can do it like this:

```
(17)
1 $totalPop = 0;
2 foreach $countyPop (@countyPops)
3 {
4 $totalPop += $countyPop;
5 }
6 print "$totalPop\n";
45373000
```

The foreach line looks at each row of @countyPops in turn, assigning its value to the variable $countyPop; successive values of that variable are added to $totalPop, which begins as zero and ends containing the overall cumulative total.

![](img/0d3308acf1c83d04db71fdd2267f3c0f_79_0.png)

## 15 Two-dimensional tables

In our work with the county data, I said that setting up two arrays, one for the county names and one for their populations, was not the ideal approach. The trouble is that there is nothing but numerical position in the respective sequences to tie individual population figures to the correct names. This is risky. Code-chunk (13), which set the arrays up, will never put a population figure in a wrong cell, differently-numbered from the cell containing the corresponding name; but, in real-life programming, data sets often have to be changed and updated after they are initially created, and we have set up a system here where it would be all too easy for the `@countyNames` and `@countyPops` arrays to get out of sync with one another. It *shouldn't* happen – but, with software, if something can go wrong then sooner or later it probably will.

We are really dealing with a single set of data: on paper it would be one two-dimensional table, with many rows (one for each county) and two columns. So it ought to be coded as a single array, `@counties`, within which an individual county's name and population will be a single data element. And that is easy to do.

Until now, array elements have always been scalars – numbers, or strings. But in Perl they can be anything we like, including arrays.34 What we want to do is to set up a `@counties` array, within which each row is a two-element array containing a name and a population figure. Then we have eliminated the risk of parallel arrays getting out of sync with one another. We will have mapped the two-dimensional shape of the table on paper into an electronic equivalent.

Within an array of arrays, the value in the $j$th column of the $i$th row will be identified by two pairs of square brackets:

```
$arrofarr[$i][$j]
```

So, to create the `@counties` array, we need to replace lines 16 and 17 of (13) with the following:

```
$counties[$i][0] = $name;
$counties[$i][1] = $population;
```

Thus our new version of code-chunk (13) will be:

### (18)

```
open(INFILE, "<../data/pops/countyData.txt")
or die "Cannot open input file\n";
$i = 0;
while ($a = <INFILE>)
{
if ($a !~ /\s/) {}
elsif ($a !~ /^\s*(\S.*\S)\s+(\d+)\s*$/)
{
die "bad input line: $a\n";
}
else
{
$name = $1;
$population = $2;
$name = join("", split(/\s+/, $name));
$population *= 1000;
$counties[$i][0] = $name;
$counties[$i][1] = $population;
++$i;
}
}
close(INFILE);
```

Now that we have our two-dimensional table encoded as an array of arrays, we can pick out an individual scalar data item from it using two pairs of square brackets:

```
print "$counties[40][0]\n";
Isle_of_Wight
print "$counties[40][1]\n";
97000
```

However, I said in the footnote above that Perl only behaved as if it included arrays of arrays. What we have actually done with (18) is not exactly what we seem to have done, and you need to be aware of this so that you don't get puzzled when other things you might think of doing with arrays of arrays fail to work.

The elements in the rows of @counties are not actually arrays, i.e. sets of data values; they are single items called references. We can think of a Perl reference as a sort of “pointer”, telling Perl where to find some other item (in this case, where to find another array).25 In reality, Perl arrays can be only one-dimensional. But, because array elements can be references to sets of data values, a Perl array can appear to be multi-dimensional.

One way in which this difference becomes noticeable in practice is that, if you already have an array, you cannot assign it as a whole to be an element of a larger array. So, for instance, you might have thought that rather than putting county name and county population separately into separate cells of the two-dimensional @counties array, we could instead for each county have created a two-element array, and then assigned that array as a row of @counties. In other words, we might have written the following instead of 18.16-17:

```
16 @county = ($name, $population);
17 @counties[$i] = @county; # NO!
```

That won't work. Line 16 will create a two-element array @county containing a string and a number; but line 17 will not make that array the value of an element of @counties. If you are running Perl with warnings (using perl -w) you will be warned that line 17 ought to begin with $, not @, because any element of an array must be a scalar; and if you try printing out, say, $counties[4][0], no county name will emerge.

![](img/0d3308acf1c83d04db71fdd2267f3c0f_82_0.png)
