
This is exactly like the previous example. It simply reads in each number, one by one, from the file numbers.txt and stores each of these values into the array numbers, in order.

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

```
for (i=1; i<1000; i++)
    if (freq[i] > freq[curmode])
        curmode = i;
```

This solution recognizes that if we store the index that stores the maximum value, we can also retrieve that maximum value, when necessary.

Incidentally, it's possible for a set of numbers to have more than one mode. If this occurs with our program design here, which of the modes will be identified as the answer?

If you look carefully, you'll see that we only change curmode when we find a strictly bigger value. Thus, the conclusion is that if we have multiple modes, the minimum of those modes will be identified by this program. If we changed our greater than sign to a greater than or equal to sign, then the code would identify the maximum of the modes.

If one wanted to identify all of the modes, then they would have to make one more pass through the data, after knowing how many times each mode appeared. This is left as an exercise for the reader.

```
#include <stdio.h>
#define SIZE 100
#define MAXVAL 999
int main() {
// Will store the raw data (numbers) here.
int numbers[SIZE];
// Open the array.
FILE *ifp;
ifp = fopen("numbers.txt","r");
// Read in all of the data into the array.
int i;
for (i=0; i<SIZE; i++)
    fscanf(ifp, "%d", &numbers[i]);
fclose(ifp);
// Initialising our frequency array.
int freq[MAXVAL+1];
for (i=0; i<MAXVAL+1; i++)
    freq[i] = 0;
// Update the freq. array by adding one to its count.
for (i = 0; i < SIZE; i++) {
    freq[ numbers[i] ]++;
}

// Currently, our most frequent value is 0.
int numTimesSeen = freq[0];
int value = 0;

// If we find a more frequent value, update.
for (i=1; i<MAXVAL+1; i++)
    if (freq[i] > numTimesSeen) {
        numTimesSeen = freq[i];
        value = i;
    }

printf("The most frequent value was %d.", value);
printf(" It appeared %d times.\n", numTimesSeen);

return 0;
}
```

Now, let's trace through this program with a smaller set of values. Consider an example where SIZE is 7 and MAXVAL is 8. Let the file contain the following five values: 8, 2, 3, 6, 8, and 6. After reading in our values into the numbers array and initializing the freq array, we have the following picture:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_317_0.png)

At this point, we enter the critical loop:

```
for (i = 0; i < SIZE; i++) {
    freq[numbers[i]]++;
}
```

After we set i to 0, we first need to evaluate numbers[i], which at this point in time is 8. Now, consider replacing this expression with the value 8 so that the whole statement reads

```
freq[8]++
```

It's fairly clear that this will take the current value of freq[8], which is 0, and add one to it. After this is done and we increment i to 1, we have:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_317_1.png)

At this point in time, we've tallied up one of the array values and the frequency array shows that so far, we've seen none of the values from 0 through 7 and have seen exactly one occurrence of 8.

We enter the loop again and evaluate numbers[1], which is 2. Thus, the line of code we must execute is equivalent to

```
freq[2]++;
```

This adds one to the variable freq[2]. Once we increment i to 2, we have:

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| numbers | 8 | 2 | 3 | 6 | 8 | 6 | 6 | | |
| i | | | 2 | | | | | | |
| freq | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |

Our frequency array now indicates that we have currently seen exactly one occurrence of 2 and one occurrence of 8. After we go through the loop two more times, the state of our variables is as follows:

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| numbers | 8 | 2 | 3 | 6 | 8 | 6 | 6 | | |
| i | | | | | 4 | | | | |
| freq | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 1 |

This indicates that so far, we've seen one 2, 3, 6 and 8. Continuing with the loop, when is i equal to 4, numbers[i] evaluates to 8. Thus, our whole line of code in the loop is equivalent to

```
freq[8]++;
```

Since freq[8] is currently 1, this line of code will change it to 2:

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| numbers | 8 | 2 | 3 | 6 | 8 | 6 | 6 | | |
| i | | | | | | 5 | | | |
| freq | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 2 |

This indicates that after processing the first five numbers, we have seen one occurrence of 2, 3 and 6, and two occurrences of 8. When this loop completes, the state of the variables is as follows:

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| numbers | 8 | 2 | 3 | 6 | 8 | 6 | 6 | | |
| i | | | | | | | 7 | | |
| freq | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 3 | 0 | 2 |

Now we are ready to trace through the following code segment:

```
// Currently, our most frequent value is 0.
int numTimesSeen = freq[0];
int value = 0;

// If we find a more frequent value, update.
for (i=1; i<MAXVAL; i++)
    if (freq[i] > numTimesSeen) {
        numTimesSeen = freq[i];
        value = i;
    }
```

Right after we initialize i to 1, our picture (minus the array numbers which will stay the same throughout this code segment) is as follows:

Notice that in this segment of code, the array numbers is not accessed. The reason for this is that this information is no longer necessary to solve the problem. Everything we need to solve the problem is stored in the array freq.

| Variable | Value |
|----------|-------|
| numTimesSeen | 0 |
| value | 0 |
| i | 1 |

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| freq | 0 | 0 | 1 | 1 | 0 | 0 | 3 | 0 | 2 |

When i is 1, we enter the loop and see that freq[1], which is 0, is NOT greater than numTimesSeen. Thus, the if statement isn't entered and we increment i to 2. When i is 2, we now look at freq[2], which is 1. This IS bigger than numTimesSeen, so the if statement triggers and we execute the two following lines:

```
numTimesSeen = freq[i];
value = i;
```

The first changes numTimesSeen to freq[2], which is 1. The second changes value to i, which is 2 and then we increment i to 3:

| Variable | Value |
|----------|-------|
| numTimesSeen | 1 |
| value | 2 |
| i | 3 |

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| freq | 0 | 0 | 1 | 1 | 0 | 0 | 3 | 0 | 2 |

Thus, at this point in time, our program stores that the most frequent number is 2 and that it has occurred once. Next, we go through the loop with i set at 3. We access freq[3], which is 1, and see that this ISN'T bigger than numTimesSeen. Thus, i increments to 4. When we look at freq[4] and then freq[5], both of these are
