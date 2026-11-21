+   - Then, scan the rest of the vector (from the second element down) looking for the next smallest (or, the smallest in the rest of the vector). When found, put it in the first element of the rest of the vector (again, by exchanging).

+   - Continue doing this for the rest of the vector. Once the next-to-last number has been placed in the correct location in the vector, by default the last number has been as well.

What is important in each pass through the vector is not knowing what the smallest value is, but where it is so that the exchange can be made.

This table shows the progression. The left column shows the original vector. The second column (from the left) shows that the smallest number, 70, is now in the first element in the vector. It was put there by exchanging with what had been in the first element, 85. This continues element by element, until the vector has been sorted.

| 85 | 70 | 70 | 70 | 70 | 70 |
| 70 | 85 | 80 | 80 | 80 | 80 |
| 100 | 100 | 100 | 85 | 85 | 85 |
| 95 | 95 | 95 | 95 | 91 | 91 |
| 80 | 80 | 85 | 100 | 100 | 95 |
| 91 | 91 | 91 | 91 | 95 | 100 |

This is called the *selection sort*; it is one of many different sorting algorithms.

# THE PROGRAMMING CONCEPT

The following function implements the selection sort to sort a vector:

```
mysort.m

function outv = mysort(vec)
% mysort sorts a vector using the selection sort
% Format: mysort(vector)
% Loop through the elements in the vector to end-1
for i = 1:length(vec)-1
    low = i; % stores the index of the smallest
    %Select the smallest number in the rest of the vector
    for j = i+1:length(vec)
        if vec(j) < vec(low)
            low = j;
        end
    end
end
```