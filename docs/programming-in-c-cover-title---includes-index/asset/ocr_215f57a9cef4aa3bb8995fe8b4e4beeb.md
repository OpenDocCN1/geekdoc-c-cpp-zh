# 47. Compilation Error (L-value required error)

Explanation:
The name of an array refers to the address of the first element of an array and does not have a modifiable l-value. Since it does not have a modifiable l-value, it cannot be placed on the left side of the assignment operator. Hence, writing brr=arr is not valid and leads to a compilation error.

# 48. Contents of array arr and brr are not same

Explanation:
Suppose, the array arr gets allocated at the memory location 2000 and brr gets allocated at the memory location 4000. This is shown in the figure below:

| | 1 | 2 | 3 |
|---|---|---|---|
| arr | 2000 | 2002 | 2004 |
| brr | 4000 | 4002 | 4004 |

Since, the name of the array refers to the address of the first element of the array, arr refers to 2000 and brr refers to 4000. The addresses are not equal (in fact they can never be) and, hence, the printf statement of the else body gets executed to produce the mentioned result.

# 49. 11
139721EA 1367.21EA

Explanation:

> Backward Reference: Refer to the explanations given in Answer numbers 15 and 20.

The name of type ‘array of type ’ is implicitly converted to pointer of type ‘pointer to l’ (with two exceptions). The pointer refers to the address of the first element of the array. Hence, the initialization statement int *ptr =a; initializes ptr with the address of the first element of the array.

```
ptr
71EA
22A8
   a
[0] [1] [2] [3] [4]
  2   3   4   5
21EA-1E 21EC-ED 21EE-2F 21F0-F1 21F2-F3
(97)
```

Therefore, ‘a’ and ‘ptr’ give the value of the first element of the array, and a ptr give the address of the first element of the array (i.e. base address of the array).

> The mentioned addresses are in hexadecimal number system.

# 50. Compilation error (L-value required error)

Explanation:

> Backward Reference: Refer to the explanation given in Answer number 15.

The name arr refers to the address of the first element of the array and brr refers to the base address of the entire array. Both arr and brr are constant objects and do not have a modifiable l-value. The increment operator can operate only on operands that have a modifiable l-value. Hence, the expressions ++arr and ++brr are erroneous.