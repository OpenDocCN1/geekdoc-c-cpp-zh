
Here is a function that implements this algorithm:

```
function indexvec = createind(vec)
% createind returns an index vector for the
% input vector in ascending order
% Format: createind(inputvector)
% Initialize the index vector
len = length(vec);
indexvec = 1:len;

for i = 1:len-1
    indlow = i;
    for j=i+1:len
        % Compare values in the original vector
        if vec(indexvec(j)) < vec(indexvec(indlow))
            indlow = j;
        end
    end
    % Exchange elements in the index vector
    temp = indexvec(i);
    indexvec(i) = indexvec(indlow);
    indexvec(indlow) = temp;
end
end
```

For example, for the grades vector just given:

```
>>> clear grade_index

>>> grade_index = createind(grades)
grade_index =
     2     5     1     6     4     3

>>> grades(grade_index)
ans =
    70    80    85    91    95   100
```

### 12.4.1 Indexing into Vectors of Structures

Often, when the data structure is a vector of structures, it is necessary to iterate through the vector in order by different fields. For example, for the _packages_ vector defined previously, it may be necessary to iterate in order by the _cost_ or by the _price_ fields.

Rather than sorting the entire vector of structures based on these fields, it may be more efficient to index into the vector based on these fields; so, for example, to have an index vector based on _cost_ and another based on _price_.

| item_no | cost | price | code |
|---|---|---|---|
| 123 | 19.99 | 39.95 | g |
| 456 | 5.99 | 49.99 | l |
| 587 | 11.11 | 33.33 | w |

| | |
|---|---|
| 1 | 2 |
| 2 | 3 |
| 3 | 1 |

| | |
|---|---|
| 1 | 3 |
| 2 | 1 |
| 3 | 2 |

These index vectors would be created as before, comparing the fields, but exchanging the entire structures. Once the index vectors have been created, they can be used to iterate through the packages vector in the desired order. For example, the function to print the information from packages has been modified so that, in addition to the vector of structures, the index vector is also passed and the function iterates using that index vector.

```
printpackind.m
function printpackind(packstruct, indvec)
% printpackind prints a table showing all
% values from a vector of packages structures
% using an index vector for the order
% Format: printpackind(vector of packages, index vector)
fprintf('Item # Cost Price Code\n')
no_packs = length(packstruct);
for i = 1:no_packs
    fprintf('%5d %6.2f %6.2f %3c\n', ...
    packstruct(indvec(i)).item_no, ...
    packstruct(indvec(i)).cost, ...
    packstruct(indvec(i)).price, ...
    packstruct(indvec(i)).code)
end
end
```

```
>> printpackind(packages, cost_ind)
Item # Cost Price Code
456 5.99 49.99 l
587 11.11 33.33 w
123 19.99 39.95 g
>> printpackind(packages, price_ind)
Item # Cost Price Code
587 11.11 33.33 w
123 19.99 39.95 g
456 5.99 49.99 l
```

## PRACTICE 12.4

Modify the function createind to create the cost_ind index vector.

## 12.5 SEARCHING

Searching means looking for a value (a key) in a list or in a vector. We have already seen that MATLAB has a function, find, which will return the indices in an array that meet a criterion. To examine the programming methodologies, we will, in this section, examine two search algorithms:

- sequential search
- binary search

### 12.5.1 Sequential Search

A sequential search is accomplished by looping through the vector element by element starting from the beginning, looking for the key. Normally, the index of the element in which the key is found is what is returned. For example, here is a function that will search a vector for a key and return the index or the value 0 if the key is not found:

```
function index = seqsearch(vec, key)
% seqsearch performs an inefficient sequential search
% through a vector looking for a key; returns the
% index
% Format: seqsearch(vector, key)

len = length(vec);
index = 0;

for i = 1:len
    if vec(i) == key
        index = i;
    end
end
end
```

Here are two examples of calling this function:

```
>> values = [85 70 100 95 80 91];
>> key = 95;
>> seqsearch(values, key)
ans =
    4

>> seqsearch(values, 77)
ans =
    0
```

This example assumes that the key is found only in one element in the vector. Also, although it works, it is not a very efficient algorithm. If the vector is large, and the key is found in the beginning, this still loops through the rest of the vector. An improved version would loop until the key is found or the entire vector has been searched. In other words, a **while** loop is used rather than a **for** loop; there are two parts to the condition.

```
smartseqsearch.m

function index = smartseqsearch(vec, key)
% Smarter sequential search: searches a vector
% for a key that ends when it is found
% Format: smartseqsearch(vector, key)
len = length(vec);
index = 0;
i = 1;
while i < len && vec(i) ~= key
    i = i + 1;
end
if vec(i) == key
    index = i;
end
end
```

### 12.5.2 Binary Search

The **binary search** assumes that the vector has been sorted first. The algorithm is similar to the way it works when looking for a name in a phone directory (which is sorted alphabetically). To find the value of a key:

- look at the element in the middle:
  - if that is the key, the index has been found
  - if it is not the key, decide whether to search the elements before or after this location and adjust the range of values in which the search is taking place and start this process again.

To implement this, we will use variables **low** and **high** to specify the range of values in which to search. To begin, the value of **low** will be 1, and the value of **high** will be the length of the vector. The variable **mid** will be the index of the element in the middle of the range from **low** to **high**. If the key is not found at **mid**, there are two possible ways to adjust the range. If the key is less than the value at **mid**, we change **high** to **mid - 1**. If the key is greater than the value at **mid**, we change **low** to **mid + 1**.

An example is to search for the key of 91 in the vector

| 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|
| 70 | 80 | 85 | 91 | 95 | 100 |

The following table shows what will happen in each iteration of this search algorithm.

| Iteration | Low | High | Mid | Found? | Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 6 | 3 | No | Move low to mid + 1 |
| 2 | 4 | 6 | 5 | No | Move high to mid - 1 |
| 3 | 4 | 4 | 4 | Yes | Done! Index is mid |

The key was found in the fourth element of the vector.

Another example: search for the key of 82.

| Iteration | Low | High | Mid | Found? | Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 6 | 3 | No | Move high to mid - 1 |
| 2 | 1 | 2 | 1 | No | Move low to mid + 1 |
| 3 | 2 | 2 | 2 | No | Move low to mid + 1 |
| 4 | 3 | 2 | | | This ends it! |

The value of low cannot be greater than high; this means that the key is not in the vector. So, the algorithm repeats until either the key is found or until low > high, which means that the key is not there.

The following function implements this binary search algorithm. The function receives two arguments: the sorted vector and a key (alternatively, the function could sort the vector). The values of low and high are initialized to the first and last indices in the vector. The output argument outind is initialized to 0, which is the value that the function will return if the key is not found. The function loops until either low is greater than high, or until the key is found.

```
binsearch.m

function outind = binsearch(vec, key)
% binsearch searches through a sorted vector
% looking for a key using a binary search
% Format: binsearch(sorted vector, key)

low = 1;
high = length(vec);
outind = 0;

while low < high && outind == 0
    mid = floor((low + high)/2);
    if vec(mid) == key
        outind = mid;
    elseif key < vec(mid)
        high = mid - 1;
    else
        low = mid + 1;
    end
end

end
