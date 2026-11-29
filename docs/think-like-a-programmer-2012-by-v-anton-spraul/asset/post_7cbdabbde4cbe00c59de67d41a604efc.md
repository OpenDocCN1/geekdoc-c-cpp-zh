
problems. As part of a validation report, we might write a loop to count the number of negative values in the array:

```cpp
const int ARRAY_SIZE = 10;
int countNegative = 0;
for (int i = 0; i < ARRAY_SIZE; i++) {
   if (vendorPayments[i] < 0) countNegative++;
}
```

## Solving Problems with Arrays

Once you have the common operations understood, solving an array problem is not much different than solving problems with simple data, as we did in the previous chapter. Let's take one example and run all the way through it using the techniques of the previous chapter and any of the common operations for arrays that we might need.

### PROBLEM: FINDING THE MODE

In statistics, the mode of a set of values is the value that appears most often. Write code that processes an array of survey data, where survey takers have responded to a question with a number in the range -1–10, to determine the mode of the data set. For our purpose, if multiple modes exist, any may be chosen.

In this problem, we're asked to retrieve one of the values from an array. Using the techniques of searching for analogies and starting with what we know, we might hope that we can apply some variation of the retrieval technique we have already seen: finding the largest value in an array. That code works by storing the largest value seen thus far in a variable. The code then compares each subsequent value to this variable, replacing it if necessary. The analogous method here would be to say we'd store the most frequently seen value thus far in a variable and then replace the value in the variable whenever we discovered a more common value in the array. When we say it like that, in English, it almost sounds as if it could work, but when we think about the actual code, we discover the problem. Let's take a look at a sample array and size constant for this problem:

```cpp
const int ARRAY_SIZE = 12;
int surveyData[ARRAY_SIZE] = { 4, 7, 3, 8, 9, 7, 3, 9, 9, 3, 3, 10};
```

The mode of this data is 3 because 3 appears four times, which is more often than any other value. But if we're processing this array sequentially, as we do for the “highest value” problem, at what point do we decide that 3 is our mode? How do we know, when we have encountered the fourth and final appearance of 3 in the array, that it is indeed the fourth and final appearance? There doesn't seem to be any way to discover this information with a single, sequential processing of the array data.

So let's turn to one of our other techniques: simplifying the problem. What if we made things easier on ourselves by putting all occurrences of the same number together? So, for example, what if our sample array survey data looked like this:

```cpp
int surveyData[ARRAY_SIZE] = { 4, 7, 7, 9, 9, 9, 8, 3, 3, 3, 10};
```

Now both of the 7s are together, the 9s are together, and the 3s are together. With the data grouped in this manner, it seems that we should be able to sequentially process the array to find the mode. Processing the array by hand, it’s easy to count the occurrences of each value, because you just keep counting down the array until you find the first number that’s different. Converting what we can do in our head into programming statements, however, can be tricky. So before we try writing the code for this simplified problem, let’s write some pseudocode, which is programming-like statements that are not entirely English or C++ but something in between. This will remind us what we’re trying to do with each statement we need to write.

```
int mostFrequent = 0; ①;
int highestFrequency = 0; ②;
int currentFrequency = 0;
for (int i = 0; i < ARRAY_SIZE; i++) { ③
    currentFrequency++;
    if (surveyData[i] is LAST OCCURRENCE OF A VALUE) { ④
        if (currentFrequency > highestFrequency) { ⑤
            highestFrequency = currentFrequency;
            mostFrequent = surveyData[i];
        }
        currentFrequency = 0;
    }
}
```

There is no right or wrong way to write pseudocode, and if you use this technique, you should adopt your own style. When I write pseudocode, I tend to write legal C++ for any statement I’m already confident about and then spell out in English the places where I still have thinking to do. Here, we know that we will need a variable (mostFrequent) to hold the most frequently found value so far, which at the end of the loop will be the mode once we’ve written everything correctly. We also need a variable to store how often that value occurs (highestFrequency) so we have something to compare against. Finally, we need a variable we can use to count the number of occurrences of the value we’re currently tracking as we sequentially process the array (currentFrequency). We know we need to initialize our variables. For currentFrequency, it logically has to start at 0, but it’s not clear how we need to initialize the other variables yet, without the other code in place. So let’s just drop in question marks ⑥ to remind us to look at that again later.

The loop itself is the same array-processing loop we’ve already seen, so that’s already in final form ⑦. Inside the loop, we increment the variable that counts the occurrences of the current value ⑧, and then we reach the pivotal statement. We know we need to check to see whether we’ve reached the last occurrence of a particular value ①. The pseudocode allows us to skip figuring out the logic for now and sketch out the rest of the code. If this is the last occurrence of the value, though, we know what to do because this is like the “highest value” code: We need to see whether this value’s count is higher than the highest seen so far. If it is, this value becomes the new most frequent value ②. Then, because the next value read will be the first occurrence of a new value, we reset our counter ③.

Let’s return to the if statement logic we skipped. How do we know whether this is the last occurrence of a value in the array? Because the values in the array are grouped, we know whether a value is the last occurrence when the next value in the array is something different: in C++ terms, when surveyData[i] and surveyData[i + 1] are not equal. Furthermore, the last value in the array is also the last occurrence of some value, even though there’s not a next value. We can check for this by checking to see whether i == ARRAY_SIZE - 1, in which case this is the last value in the array.

With all of that figured out, let’s think about those initial values for our variables. Remember with the “highest value” array-processing code, we initialized our “highest so far” variable to the first value in the array. Here, the “most frequently seen” value is represented by two variables, mostFrequent for the value itself and highestFrequency for the number of occurrences. It would be great if we could initialize mostFrequent to the first value that appears in the array and highestFrequency to its frequency count, but there’s no way to determine the first value’s frequency until we get into the loop and start counting. At this point, it might occur to us that the first value’s frequency, whatever it is, would be greater than zero. Therefore, if we set highestFrequency to zero, once we reach the last occurrence of the first value, our code will replace mostFrequent and highestFrequency with the numbers for the first value anyway. The completed code looks like this:

```cpp
int mostFrequent;
int highestFrequency = 0;
int currentFrequency = 0;

for (int i = 0; i < ARRAY_SIZE; i++) {
    currentFrequency++;
    ①if (surveyData[i] IS LAST OCCURRENCE OF A VALUE)
    ②if (i == ARRAY_SIZE - 1 || surveyData[i] != surveyData[i + 1]) {
        if (currentFrequency > highestFrequency) {
            highestFrequency = currentFrequency;
            mostFrequent = surveyData[i];
        }
        currentFrequency = 0;
    }
}
```

In this book, we won’t talk much about pure style issues, such as documentation (commenting) style, but since we are using pseudocode on this problem, I want to mention a tip. I’ve noticed that the lines I leave as “plain English” in the pseudocode are the lines that benefit most from a comment
