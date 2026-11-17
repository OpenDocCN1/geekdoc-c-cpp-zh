shows that the 10th most common boy's name was Joseph, with 260,365 births, or 1.2681 percent of all births during that period. The 10th most common girl's name was Megan. Why are there many more Josephs than Megans? Parents seem to use a wider set of girl's names, making each one of them less frequent.

Let us test that conjecture, by determining the names given to the top 50 percent of boys and girls in the list.

To process each line, we first read the rank:

```
int rank;
in_file >> rank;
```

We then read a set of three values for the boy's name:

```
string name;
int count;
double percent;
in_file >> name >> count >> percent;
```

Then we repeat that step for girls. Because the actions are identical, we supply a helper function process_name for that purpose. To stop processing after reaching 50 percent, we can add up the frequencies and stop when they reach 50 percent. However, it turns out to be a bit simpler to initialize a total with 50 and subtract the frequencies. We need separate totals for boys and girls. When a total falls below 0, we stop printing. When both totals fall below 0, we stop reading.

![](bbox=[0.67, 0.16, 0.92, 0.34])

Sellers of personalized items can find trends in popular names by processing data files from the Social Security Administration.

![](bbox=[0.37, 0.5, 0.82, 0.9])

Figure 1 Querying Baby Names