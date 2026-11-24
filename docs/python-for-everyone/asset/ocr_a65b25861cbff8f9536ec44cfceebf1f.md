![](bbox=[0.14, 0.09, 0.9, 0.26])

# Figure 12 A Dictionary of Lists for Tabular Data

A complete solution that prints the data in the tabular format above is provided below.

```
ch08/icecreamsales.py

1  ##
2  #  This program processes a collection of sales data for flavors of ice cream
3  #  and prints a report sorted by flavor.
4  #
5
6  def main() :
7      salesData = readData("icecream.txt")
8      printReport(salesData)
9
10 ## Reads the data.
11 # @param filename the name of the input file
12 # @return a dictionary whose keys are ice cream flavors and whose values are sales data
13 #
14 def readData(filename) :
15     # Create an empty dictionary.
16     salesData = {}
17
18     infile = open(filename, "r")
19
20     # Read each record from the file.
21     for line in infile :
22         fields = line.split(";")
23         flavor = fields[0]
24         salesData[flavor] = buildList(fields)
25
26     infile.close()
27     return salesData
28
29 ## Builds a list of store sales contained in the fields split from a string.
30 # @param fields a list of strings comprising the record fields
31 # @return a list of floating-point values
32 #
33 def buildList(fields) :
34     storeSales = []
35     for i in range(1, len(fields)) :
36         sales = float(fields[i])
37         storeSales.append(sales)
```