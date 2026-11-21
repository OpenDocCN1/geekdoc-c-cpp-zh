| Fluid | a value | b value |
|---|---|---|
| Ethyl Alcohol | 0.246 | 0.806 |
| Water | 0.250 | 1.000 |
| Oil | 0.643 | 1.213 |

Write a script that prompts the user for a value for F. Then, create an x-vector (you decide on the values) and then a y-vector using the above equation (write a function for this). Plot the above, which models the wave pattern of a fluid when perturbed. Do this for the three different fluids; plot the values above and compare them.

42. A file called costsales.dat stores for a company some cost and sales figures for the last n quarters (n is not defined ahead of time). The costs are in the first column and the sales are in the second column. For example, if five quarters were represented, there would be five lines in the file, and it might look like this:

![](bbox=[0.52, 0.11, 0.91, 0.36])

FIGURE 3.9 Plot of cost and sales data

```
1100 800
1233 650
1111 1001
1222 1300
999 1221
```

Write a script called salescosts that will read the data from this file into a matrix. When the script is executed it will do three things. First, it will print how many quarters were represented in the file, such as:

```
>> salescosts
There were 5 quarters in the file
```

Next, it will plot the costs using black circles (o) in a Figure Window with a legend (using default axes), as seen in Figure 3.9. Finally, the script will write the data to a new file called newfile.dat in a different order. The sales will be the first row and the costs will be the second row. For example, if the file is as shown above, the resulting file will store the following:

```
800 650 1001 1300 1221
1100 1233 1111 1222 999
```

It should not be assumed that the number of lines in the file is known.