
The "right way" to deal with commas in (12) is to use a single process to insert commas in numbers wherever they are needed: after the thousands, after the millions, and after the billions and indeed trillions if such large numbers ever arise. Line 12.15 should be changed so that it only adds the necessary zeros, without adding a comma:

```
15 $population =~ s/$/000;/;
```

and 12.16 should be replaced by a statement that inserts as many commas as needed, in the appropriate places.

So how should we rewrite line 12.16?

It might seem that we could add the g "global" pattern-matching suffix to the old 12.16, to make the substitution structure say "insert a comma before every triple of digits"; but that will not succeed in this case. Global substitutions work left to right, making a substitution at the leftmost place where they find the pattern and then looking for the next occurrence further rightwards. Inserting commas in numbers has to be done right to left. We don't put a comma after the first three digits, then after the next three, etc.; we put a comma before the last three digits, then before the three digits preceding that comma, etc. (Numbers are not written like 123,4 or 123,456,78 but like 1,234 or 12,345,678.)

We can handle this with a while loop:

```
16 while($population =~ s/(\d)(\d{3})(,|$)/$1,$2$3/); {}
```

The pattern looks for four digits before either the end of the target string or a comma, and inserts a new comma after the first of the four digits. An =~ construction returns "true" if the pattern is found and "false" if not; so the new line 12.16 will continue to insert commas into a number until the pattern no longer applies anywhere in it - in practice this will mean that the commas are inserted right to left. All the work of the while loop is done by the (condition) section, so the curly brackets following that section contain just a bare semicolon.

The point here is that, in programming, it usually pays in the long run to do things the right way, even if a "quick and dirty" alternative seems adequate for the moment. In this particular example, admittedly, it might not be difficult to cure lines 12.15-16 if and when we first start working with numbers in the billions. But that is because, inevitably in a short textbook, program (12) is only a simple "toy" example. A program to execute a real-life task will often be much longer; not only will it be considerably more difficult to track down what is going wrong when we adapt it to a new task and find that it fails to perform as expected, but when we do find the problem and try to cure it, the cure will often prove to have its own adverse knock-on effects on other parts of the program, and curing those will create further problems, until it becomes simpler to throw the old program away and start again from scratch. Taking a little extra time to "do things right" from the beginning is much the best policy.

## 12 Arrays

### 12.1 Tables with numbered cells

So far, all our variables have been _scalars_, with names having `$` as their prefix. We said that apart from scalars, for individual data items, Perl has two other types of variable, for organized sets of items: _arrays_, and _hashes_, with prefixes `@` and `%` respectively. The array type is found in most modern programming languages. The hash type is less widespread, more of a Perl speciality (though there are other languages which include it); we shall look at hashes in chapter 17.

An array is like a table, which as a whole has a single name, and within which different pieces of data occupy successive numbered rows. (Tables can have many columns as well as many rows, but for the moment think of an array as a table with a single column of cells.) This being the computing world, the initial cell of the table is numbered zero, rather than one.

Consider again our county-population data. So far, we have seen how to read these data in from a rather messy file, and print them out again as a reformatted, neater file. But we might want to hold the data within our program, so that later activities within the program can refer to various of these data items. One way to do this will be to use the input lines to build up a pair of arrays, `@countyNames` and `@countyPops`, so that `@countyNames` holds the county names in a fixed sequence, and `@countyPops` holds the population figures in the corresponding sequence. Then we can ask a question like "What is the name of county number 11?" by writing:

```
print "$countyNames[11]\n";
```

to which the answer will be:

```
Essex
```

The answer will be _Essex_ rather than _Gloucestershire_, because Bedfordshire will be county number 0 not number 1 - see above. More important, notice the dollar sign in the print statement. We have introduced the idea of arrays and said that `@countyNames` is an array, hence its name begins with the `@` symbol. But when we put square brackets after the array name in order to pick out an individual member of the array, the prefix changes to the dollar sign.

This is an odd feature of Perl which beginners usually find confusing, so it deserves a little discussion. Logically, one might expect that if, say, `@fruits` is an array, then the _n_th member of `@fruits` would be identified as `@fruits[n]`, so that one could write a statement like:

```
print @fruits[5]; # wrong!
```

That isn't how Perl works. Because item 5 of the @fruits array is an individual item, one has to write:

```
print $fruits[5];
```

damson

- even though the symbol $fruits on its own, without following square brackets, refers to nothing.

Apparently, when Perl was created, the inventor believed that users would find this the more natural thing. He was wrong there. It is generally recognized now that this decision was unfortunate (and we are promised that when Perl 6 eventually replaces the current version Perl 5, the decision will be reversed). But we shall be living with Perl 5 for a long time yet, so we just have to get used to this oddity. That is not particularly difficult to do, once we face up to the fact that the rule is different from what most of us instinctively expect.

### 12.2 An example

Let's now adapt the code (12) which we used to print out the tidied-up county data, so that it instead creates a pair of arrays containing the data: an array @countyNames containing the county names, and an array @countyPops containing the population figures in the corresponding rows. (This is not the ideal approach – we shall see a better one shortly; but it is the easiest way to start with.)

SIMPLY CLEVER

![](img/0d3308acf1c83d04db71fdd2267f3c0f_65_0.png)

![](img/0d3308acf1c83d04db71fdd2267f3c0f_65_1.png)

We will turn your CV into an opportunity of a lifetime

Do you like cars? Would you like to be a part of a successful brand? We will appreciate and reward both your enthusiasm and talent. Send us your CV. You will be surprised where it can take you.

Send us your CV on www.employerforlife.com

Click on the ad to read more

Where stretches of code do not change, instead of copying them out here I shall just write [as before], so that we can focus on the areas of code which do change.

```
(13)

1 open(INFILE, "<../data/pops/countyData.txt")
2 or die "Cannot open input file\n";
3 $i = 0;
4 while ($a = <INFILE>)
5 {
6 if [as before]
7 elseif [as before]
8 :
10 else
11 {
12 $name = $1;
13 $population = $2;
14 $name =~ s/(\S)\s+(\S)/$1_$2/g;
15 $population *= 1000;
16 $countyNames[$i] = $name;
17 $countyPops[$i] = $population;
18 ++$i;
19 }
20 }
21 close(INFILE);
```

In line 13.1 we open the input file the same as before, but this time we shall not be printing out a reformatted file, so there is no open (OUTFILE, ...). A new thing we do need to do before embarking on the while loop is to set up an index variable, $i, which will keep count of positions within the array; on each pass through the loop it will ensure that the name and population of the current county are placed in corresponding rows in the two arrays, and at the end of the loop $i will be increased by 1 ready for the next pass.

The initial row of any array is row zero, so 13.2 sets $i to that value. Of course, if human users of the software are going to find it really awkward to think about "county number 0", nothing prevents us giving $i the initial value 1, so that Bedfordshire will become county no. 1, and row 0 in both arrays will be "wasted" (it is not wasting real physical resources)! But if you choose to do that, you will have to remember that you have done it, and make sure that in the future you never carelessly try to use the value of $countyNames[0] or $countyPops[0] - which would be zero or rubbish values. It is probably easier in the long run to get used to the idea that the initial item of any array is item zero.
