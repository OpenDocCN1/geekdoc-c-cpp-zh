This is exactly like the previous example. It simply reads in each number, one by one, from the file numbers.txt and stores each of these values in to the array numbers, in order.

Next, we must initialize our frequency array:

```
int freq[MAXVAL+1];
for (i=0; i<MAXVAL+1; i++)
    freq[i] = 0;
```

Now, the critical piece of code is where we tally up the frequency of each of the values in the array numbers. A frequency array is a standard idea in programming. In each index of the array, you keep track of how many of that value you have seen. So, for example, if freq[5] = 3, this means that the value five has appeared three times in the data. Thus, whenever we see a value (call it x), we must add one to the value of freq[x]:

```
for (i = 0; i < SIZE; i++) {
    int x = numbers[i];
    freq[x]++;
}
```

The key idea here is that numbers[i] is a value that was read in from the file, so this is the index we want to access in the array freq, to indicate that we've seen numbers[i].

Typically, most programmers shorten this code as follows:

```
for (i = 0; i < SIZE; i++) {
    freq[numbers[i]]++;
}
```

After this segment of code is done, one task remains, to go through this data (freq) to figure out which number has appeared the most. In essence, we want to find which index in freq stores its maximum value.

To do this, we will assume that the best answer is 0, and then update it if we see something better:

```
int numTimesSeen = freq[0];
int value = 0;
for (i=0; i<MAXVAL+1; i++)
    if (freq[i] > numTimesSeen) {
        numTimesSeen = freq[i];
        value = i;
    }
```

This is a standard technique we've seen before, to find the largest value (or smallest value) in a group of numbers. Since we have to keep track of the index as well, we store two values: the most frequent value itself, and how many times it has been seen.

Technically, there is a way to do this with one variable:

```
int curmode = 0;
```