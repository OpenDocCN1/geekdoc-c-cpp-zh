and rightswaap and assign leftswap to rightswap ⑥, setting up the next swap in the inner loop if there is one. Finally, we have to modify our inner loop condition. Normally the inner loop in an insertion sort stops when we reach the front end of the array or when we find a value that is less than the value we are inserting. Here, we have to make a compound condition using logical or so that the loop continues past -1 grades ⑦ (because -1 will be less than any legitimate grade, thus stopping the loop prematurely).

This code solves our problem, but it's possible that it may be giving off some "bad smells." The standard insertion-sort code is easy to read, especially if you understand the gist of what it's doing, but this modified version is hard on the eyes and probably needs some comment lines if we want to be able to understand it later. Perhaps a refactoring is in order, but let's try the other approach for solving this problem and see how that reads.

The first thing we'll need is a comparison function for use with qsort. In this case, we'll be comparing two studentRecord objects, and our function will subtract one grade from the other:

```
int compareStudentRecord(const void * voida, const void * voidb) {
    studentRecord * recorda = (studentRecord *) voida;
    studentRecord * recordb = (studentRecord *) voidb;
    return recorda->grade() - recordb->grade();
}
```

Now we're ready to sort the records. We'll do this in three phases. First, we will copy all of the records that don't have a -1 grade to a secondary array, leaving no gaps. Then, we'll call qsort to sort the secondary array. Finally, we will copy the records from the secondary array back to the original array, skipping over the records with the -1 grades. The resulting code looks like this:

```
① studentRecord sortArray[arraySize];
② int sortArrayCount = 0;
③ for (int i = 0; i < arraySize; i++) {
④     if (sral[i].grade() != -1) {
⑤         sortArray[sortArrayCount] = sral[i];
⑥         sortArrayCount++;
⑦     }
⑧ }
⑨ qsort(sortArray, sortArrayCount, sizeof(studentRecord), compareStudentRecord);
⑩ sortArrayCount = 0;
⑪ for (int i = 0; i < arraySize; i++) {
⑫     if (sral[i].grade()) != -1) {
⑬         sral[i] = sortArray[sortArrayCount];
⑭         sortArrayCount++;
⑮     }
⑯ }
```

Although this code is about the same length as the other solution, it's more straightforward and easier to read. We begin by declaring our secondary array, sortArray ①, of the same size as the original array. The variable sortArrayCount is initialized to zero ②; in the first loop, we'll use this to track