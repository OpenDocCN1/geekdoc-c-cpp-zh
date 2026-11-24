```
38
39    return storeSales
40
41    # Prints a sales report.
42    # param salesData: a table composed of a dictionary of lists
43    #
44    def printReport(salesData) :
45        # Find the number of stores as the length of the longest store sales list.
46        numStores = 0
47        for storeSales in salesData.values() :
48            if len(storeSales) > numStores :
49                numStores = len(storeSales)
50
51        # Create a list of store totals
52        storeTotals = [0.0] * numStores
53
54        # Print the flavor sales.
55        for flavor in sorted(salesData) :
56            print("%-15s %7.2f flavor, end="")
57
58            flavorTotal = 0.0
59            storeSales = salesData[flavor]
60            for i in range(len(storeSales)) :
61                sales = storeSales[i]
62                flavorTotal = flavorTotal + sales
63                storeTotals[i] = storeTotals[i] + sales
64            print("%10.2f % sales, end="")
65
66            print("%15.2f % flavorTotal)
67
68        # Print the store totals.
69        print("%15s % " % "", end="")
70        for i in range(numStores) :
71            print("%10.2f % storeTotals[i], end="")
72
73        print()
74
75    # Start the program.
76    main()
```

![](bbox=[0.11, 0.64, 0.25, 0.72])

+   11. Why can't we use a dictionary of sets to store the sales data for the ice cream flavors?
+   12. What happens if we try to create a set of lists?
+   13. In the buildIndex.py program, when adding a page number to a set, we do not add the set back to the dictionary. Why does this work?
+   14. Write a function that searches the dictionary of lists from Section 8.3.2 to find the flavor of ice cream with the highest sales in any store.
+   15. Suppose the owner of the ice cream stores in Section 8.3.2 wants to find out which flavors sell well in every store. Specifically, for each store, which flavors had sales of at least $8,000? What complex structure can be used to answer this question?

**Practice It** Now you can try these exercises at the end of the chapter: R8.6, P8.6.