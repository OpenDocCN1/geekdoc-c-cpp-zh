problems. As part of a validation report, we might write a loop to count the number of negative values in the array:

```
```cpp
const int ARRAY_SIZE = 10;
int countNegative = 0;
for (int i = 0; i < ARRAY_SIZE; i++) {
   if (vendorPayments[i] < 0) countNegative++;
}
```
```

# # Solving Problems with Arrays

Once you have the common operations understood, solving an array problem is not much different than solving problems with simple data, as we did in the previous chapter. Let's take one example and run all the way through it using the techniques of the previous chapter and any of the common operations for arrays that we might need.

# ## PROBLEM: FINDING THE MODE

In statistics, the mode of a set of values is the value that appears most often. Write code that processes an array of survey data, where survey takers have responded to a question with a number in the range -1–10, to determine the mode of the data set. For our purpose, if multiple modes exist, any may be chosen.

In this problem, we're asked to retrieve one of the values from an array. Using the techniques of searching for analogies and starting with what we know, we might hope that we can apply some variation of the retrieval technique we have already seen: finding the largest value in an array. That code works by storing the largest value seen thus far in a variable. The code then compares each subsequent value to this variable, replacing it if necessary. The analogous method here would be to say we'd store the most frequently seen value thus far in a variable and then replace the value in the variable whenever we discovered a more common value in the array. When we say it like that, in English, it almost sounds as if it could work, but when we think about the actual code, we discover the problem. Let's take a look at a sample array and size constant for this problem:

```
```cpp
const int ARRAY_SIZE = 12;
int surveyData[ARRAY_SIZE] = { 4, 7, 3, 8, 9, 7, 3, 9, 9, 3, 3, 10};
```
```

The mode of this data is 3 because 3 appears four times, which is more often than any other value. But if we're processing this array sequentially, as we do for the “highest value” problem, at what point do we decide that 3 is our mode? How do we know, when we have encountered the fourth and final appearance of 3 in the array, that it is indeed the fourth and final appearance? There doesn't seem to be any way to discover this information with a single, sequential processing of the array data.