# LISTING 7-17 (continued)

```
LineOut[i][j]=sqrt((float)LineIn[i][j]);
	);
	return i;
	) &
tbb::make_filter<int,void>(
	filter::serial_in_order, [&pOutputFile] (int i) {
		for (int j = 0; j < LINE_LENGTH; j++)
			fprintf(pOutputFile,"%f ",LineOut[i][j]);
		fprintf(pOutputFile,"\n");
		});
	)
	)
```

code snippet Chapter7\\7-17.cpp

![](bbox=[0.04, 0.4, 0.12, 0.45])

# LISTING 7-18: Using an alternate TBB filter

```
tbb::make_filter<int,int>(
	filter::parallel, [](int i) -> int {
		for (int j = 0; j < LINE_LENGTH; j++)
			LineOut[i][j]=sqrt((float)LineIn[i][j]);
		return i;
		})
	) &
	.
```

code snippet Chapter7\\7-18.cpp

# PARALLELIZING LINKED LISTS

A linked list consists of a number of data nodes that are daisy-chained together via a pointer, as shown in Figure 7-9. The end of the iteration space is not known in advance, and has to be detected by looking for a NULL value in the Next pointer. Linked lists can have nodes inserted or deleted dynamically.

![](bbox=[0.1, 0.76, 0.55, 0.94])

FIGURE 7-9: The linked list construct