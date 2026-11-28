# Program 16-19 (continued)

```
12 {
13     // The two words and a copy of the first word
14     char str1[] = "spot";
15     char str1Copy[] = "spot";
16     char str2[] = "stop";
17
18     // These vectors hold the list of transpositions
19     vector<int> transpose;
20     vector<int> reverse_transpose;
21
22     // Sort the two words
23     cout << "The first word is " << str1 << endl
24          << "The second word is " << str2 << endl;
25     sort(str1, 4, transpose);
26     sort(str2, 4, reverse_transpose);
27
28     // Apply the first list of transpositions
29     cout << "The transformation steps are: " << endl;
30     cout << str1Copy << " ";
31     for (int k = 0; k < transpose.size(); k++)
32     {
33         int index = transpose[k];
34         swap(str1Copy[index], str1Copy[index + 1]);
35         cout << str1Copy << " ";
36     }
37
38     // Apply the second list of transpositions in reverse order
39     for (int k = reverse_transpose.size()-1; k >=0 ; k--)
40     {
41         int index = reverse_transpose[k];
42         swap(str1Copy[index], str1Copy[index + 1]);
43         cout << str1Copy << " ";
44     }
45     cout << endl;
46     return 0;
47 }
48
49 //********************************************************************
50 // This is a version of Bubblesort that saves a list of all   *
51 // transpositions that are needed to sort the list            *
52 //********************************************************************
53 void sort(char str[], int size, vector<int>& transpositions)
54 {
55     // Last index of portion yet to be sorted
56     int upperBound = size-1;
57
58     while (upperBound > 0)
59     {
60         for (int k = 0; k < upperBound; k++ )
61         {
62             if (str[k] > str[k+1])
```