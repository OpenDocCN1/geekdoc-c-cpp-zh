
## 7.8 Problem: Counting the Occurrences of Each Letter

This section presents a program to count the occurrences of each letter in an array of characters.

The program does the following:

- 1. Generate 100 lowercase letters randomly and assign them to an array of characters, as shown in Figure 7.5a. As discussed in Section 7.4a, “Case Study: Generating Random Characters,” a random lowercase letter can be generated using static_cast<char>('a' + rand() % ('z' - 'a' + 1))

- 2. Count the occurrences of each letter in the array. To do so, declare an array, say counts of 26 int values, each of which counts the occurrences of a letter, as shown in Figure 7.5b. That is, counts[0] counts the number of a’s, counts[1] counts the number of b’s, and so on.

![](img/ee1edca5e149dc7b6a059a942086b278_308_0.png)

FIGURE 7.5 The chars array stores 100 characters and the counts array stores 26 counts, each counting the occurrences of a letter.

Listing 7.8 gives the complete program.

```
LISTING 7.8 CountLettersInArray.cpp
1 #include <iostream>
2 #include <ctime>
3 using namespace std;
4
5 const int NUMBER_OF_LETTERS = 26;
6 const int NUMBER_OF_RANDOM_LETTERS = 100;
7 void createArray(char []);
8 void displayArray(const char []);
9 void countLetters(const char [], int []);
10 void displayCounts(const int [], int);
11
12 int main()
13 {
14 // Declare and create an array
15 char chars[NUMBER_OF_RANDOM_LETTERS];
16
17 // Initialize the array with random lowercase letters
18 createArray(chars);
19
20 // Display the array
21 cout << "The lowercase letters are: " << endl;
22 displayArray(chars);
```

26 letters

hundred letters

function prototypes

chars array

assign random letters

display array

```
23 // Count the occurrences of each letter
24
25 int counts[NUMBER_OF_LETTERS];
26
27 // Count the occurrences of each letter
28 countLetters(chars, counts);
29
30 // Display counts
31 cout << "\nThe occurrences of each letter are: " << endl;
32 displayCounts(counts);
33
34 return 0;
35 }
36
37 // Create an array of characters
38 void createArray(char chars[])
39 {
40 // Create lowercase letters randomly and assign
41 // them to the array
42 srand(time(0));
43 for (int i = 0; i < NUMBER_OF_RANDOM_LETTERS; i++)
44 chars[i] = static_cast<char>('a' + rand() % ('z' - 'a' + 1));
45 }
46
47 // Display the array of characters
48 void displayArray(const char chars[])
49 {
50 // Display the characters in the array 20 on each line
51 for (int i = 0; i < NUMBER_OF_RANDOM_LETTERS; i++)
52 {
53 if ((i + 1) % 20 == 0)
54 cout << chars[i] << " " << endl;
55 else
56 cout << chars[i] << " ";
57 }
58 }
59
60 // Count the occurrences of each letter
61 void countLetters(const char chars[], int counts[])
62 {
63 // Initialize the array
64 for (int i = 0; i < NUMBER_OF_LETTERS; i++)
65 counts[i] = 0;
66
67 // For each lowercase letter in the array, count it
68 for (int i = 0; i < NUMBER_OF_RANDOM_LETTERS; i++)
69 counts[chars[i] - 'a']++;
70 }
71
72 // Display counts
73 void displayCounts(const int counts[])
74 {
75 for (int i = 0; i < NUMBER_OF_LETTERS; i++)
76 {
77 if ((i + 1) % 10 == 0)
78 cout << counts[i] << " " << static_cast<char>(i + 'a') << endl;
79 else
80 cout << counts[i] << " " << static_cast<char>(i + 'a') << " ";
81 }
82 }
```

The lowercase letters are:
```
p y a o u n s u i b t h y g w q l b y o
x v b r i g h i x w v c g r a s p y i z
n f j v c j c a c v l a j r x r d t w q
m a y e v m k d m e m o j i v k m e v t a
r m o u v d h f o o x d g j u u w r i q h
```

The occurrences of each letter are:
```
6 a 3 b 4 c 4 d 3 e 2 f 4 g 4 h 6 i 4 j
2 k 2 l 6 m 2 n 6 o 2 p 3 q 6 r 2 s 3 t
4 u 8 v 4 w 4 x 5 y 1 z
```

The createArray function (lines 38–45) generates an array of 100 random lowercase letters and assigns them in array chars. The countLetters function (lines 61–70) counts the occurrence of letters in chars and stores the counts in the array counts. Each element in counts stores the number of occurrences of a letter. The function processes each letter in the array and increases its count by one. A brute force approach to count occurrences of each letter might be as follows:

```
for (int i = 0; i < NUMBER_OF_RANDOM_LETTERS; i++)
if (chars[i] == 'a')
counts[0]++;
else if (chars[i] == 'b')
counts[1]++;
...
```

But a better solution is given in lines 68–69.

```
for (int i = 0; i < NUMBER_OF_RANDOM_LETTERS; i++)
counts[chars[i] - 'a']++;
```

If the letter (chars[i]) is 'a', the corresponding count is counts['a' - 'a'] (i.e., counts[0]) If the letter is 'b', the corresponding count is counts['b' - 'a'] (i.e., counts[1]) since the ASCII code of 'b' is one more than that of 'a'. If the letter is 'z', the corresponding count is counts['z' - 'a'] (i.e., counts[25]) since the ASCII code of 'z' is 25 more than that of 'a'.

## 7.9 Searching Arrays

> If an array is sorted, binary search is more efficient than linear search for finding an element in the array.

Searching is the process of looking for a specific element in an array—for example, discovering whether a certain score is included in a list of scores. Searching is a common task in computer programming. Many algorithms and data structures are devoted to searching. This section discusses two commonly used approaches: linear search and binary search.

### 7.9.1 The Linear Search Approach

The linear search approach compares the key element key sequentially with each element in the array. The function continues to do so until the key matches an element in the array or the array is exhausted. If a match is made, the linear search returns the index of the element in the array that matches the key. Otherwise, the search returns -1. The linearSearch function in Listing 7.9 gives the solution:

LISTING 7.9 LinearSearch.cpp

```
int linearSearch(const int list[], int key, int arraySize)
{
   for (int i = 0; i < arraySize; i++)
   {
      if (key == list[i])
         return i;
   }
   return -1;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_311_0.png)

Please trace the function using the following statements:

```
int list[] = {1, 4, 4, 2, 5, -3, 6, 2};
int i = linearSearch(list, 4, 8); // Returns 1
int j = linearSearch(list, -4, 8); // Returns -1
int k = linearSearch(list, -3, 8); // Returns 5
```

The linear search function compares the key with each element in the array. The elements in the array can be in any order. On average, the algorithm will have to compare half of the elements before finding the key if it exists. Since the execution time of a linear search increases linearly as the number of array elements increases, linear search is inefficient for a large array.

### 7.9.2 The Binary Search Approach

Binary search is the other common search approach for a list of values. It requires that the elements in the array already be ordered. Assume that the array is in ascending order. The binary search first compares the key with the element in the middle of the array. Consider the following cases:

- If the key is less than the middle element, you only need to continue to search in the first half of the array.
- If the key is equal to the middle element, the search ends with a match.
- If the key is greater than the middle element, you only need to continue to search in the second half of the array.

Clearly, the binary search function eliminates at least half of the array after each comparison. Sometimes you eliminate half of the elements, and sometimes you eliminate more than one. Suppose that the array has n elements. For convenience, let n be a power of 2. After the first comparison, n/2 elements are left for further search; after the second comparison, (n/2)/2 elements are left for further search. After the kth comparison, n/2k elements are left for further search. When k = log2n, only one element is left in the array, and you need only one more comparison. In the worst case, therefore, when using the binary search approach, you need log2n+1 comparisons to find an element in the sorted array. In the worst case, for a list of 1024 (2^10) elements, binary search requires only eleven comparisons whereas a linear search requires 1024. The portion of the array being searched shrinks by half at each comparison. Let low and high denote, respectively, the first index and last index of the subarray. Initially, low is 0 and high is listSize-1. Let mid denote the index of the middle element. So mid is (low + high)/2. Figure 7.6 shows how to find key 11 in the list {2, 4, 7, 10, 11, 45, 50, 59, 60, 66, 69, 70, 79} using binary search.

![](img/ee1edca5e149dc7b6a059a942086b278_311_1.png)
