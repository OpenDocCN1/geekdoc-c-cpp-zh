```
OutputEquilateral outType = new OutputEquilateral(1.0,0.0);
outType.AddItem(coverType, 1);
outType.AddItem(coverType, 2);
outType.AddItem(coverType, 3);
outType.AddItem(coverType, 4);
outType.AddItem(coverType, 5);
outType.AddItem(coverType, 6);
outType.AddItem(coverType, 7);
norm.AddOutputField(outType, true);
```

The **OutputEquilateral** object created above will actually create six output fields. As previously discussed, in this chapter, equilateral normalization actually one less than the number of items provided. As a result, you must have at least three item classes for equilateral normalization to be effective.

# ## Using Segregators

Segregators are used to exclude certain records from normalization. You can segregate based on input field values, or you can simply segregate a certain percentage of the record. This can allow you exclude certain records all together, or simple segregate records into different sets. This can be a very effective way to build a training and evaluation set.

All Encog segregators implement the **ISegregator** interface. The following sections will examine the different Encog segregation types.

# ## Using IndexRangeSegregator

The **IndexRangeSegregator** is useful when you know exactly how many records are in your dataset and you would like to specify a certain range. For example, if you had 10,000 records, and you knew that you wanted records 1 through 7,500, you might choose to use an **IndexRangeSegregator**. The following lines of code illustrate this concept.

```
IndexSampleSegregator segregator =
new IndexRangeSegregator(0,7499);
norm.AddSegregator(segregator);
```

There are several disadvantages to this simple of an approach. First, you must know exactly how many values there are to normalize. Second, the