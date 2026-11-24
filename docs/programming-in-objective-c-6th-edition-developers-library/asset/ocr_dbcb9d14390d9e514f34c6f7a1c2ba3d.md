9. After completing exercise 8, add the following methods to the `Calculator` class and test them:

Click here to view code image

```
- (double) changeSign; // change sign of accumulator
- (double) reciprocal; // 1/accumulator
- (double) xSquared; // accumulator squared
```

10. Add a memory capability to the `Calculator` class from Program 4.6. Implement the following method declarations and test them:

Click here to view code image

```
- (double) memoryClear; // clear memory
- (double) memoryStore; // set memory to accumulator
- (double) memoryRecall; // set accumulator to memory
- (double) memoryAdd: (double) value; // add value into memory
- (double) memorySubtract: (double) value; // subtract value from memory
```

The last two methods set the accumulator and perform the indicated operation on memory. Have all the methods return the value of the accumulator.