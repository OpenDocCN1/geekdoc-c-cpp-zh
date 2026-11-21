# THE EFFICIENT METHOD

Close inspection reveals that the function accomplishes the same task as the built-in **sign** function!

```
>> sign(mat)
ans =
 0   1  -1
-1   0   1
```

Another example of a common application on a vector is to find the minimum and/or maximum value in the vector.

# THE PROGRAMMING CONCEPT

For instance, the algorithm to find the minimum value in a vector is as follows:

+   - The working minimum (the minimum that has been found so far) is the first element in the vector to begin with.
+   - Loop through the rest of the vector (from the second element to the end).
+     - If any element is less than the working minimum, then that element is the new working minimum.

The following function implements this algorithm and returns the minimum value found in the vector.

myminvec.m

```
function outmin = myminvec(vec)
% myminvec returns the minimum value in a vector
% Format: myminvec(vector)
outmin = vec(1);
for i = 2:length(vec)
    if vec(i) < outmin
        outmin = vec(i);
    end
end
```

```
>> vec - [3 8 99 -1];
>> myminvec(vec)
ans =
 -1
>> vec - [3 8 99 11];
>> myminvec(vec)
ans =
 3
```

> **Note**
> An **if** statement is used in the loop rather than an **if-else** statement. If the value of the next element in the vector is less than **outmin**, then the value of **outmin** is changed, otherwise, no action is necessary.