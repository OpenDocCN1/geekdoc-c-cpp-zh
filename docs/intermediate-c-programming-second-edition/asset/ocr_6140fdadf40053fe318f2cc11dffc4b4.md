```
10 if (low > high) // array has no element
11 { return -1; }
12 int ind = (low + high) / 2;
13 if (arr[ind] == key) // found
14 { return ind; }
15 if (arr[ind] > key) // discard arr[ind] to arr[high]
16 { return binarySearchHelp(arr, low, ind - 1, key); }
17 return binarySearchHelp(arr, ind + 1, high, key);
18 }
19 int binarySearch(int * arr, int len, int key)
20 {
21 return binarySearchHelp(arr, 0, len - 1, key);
22 }
23 void printArray(int * arr, int len);
24 int main(int argc, char * argv)
25 {
26 if (argc < 2)
27 {
28 printf("need a positive integer\\n");
29 return EXIT_FAILURE;
30 }
31 int num = strtol(argv[1], NULL, 10);
32 if (num <= 0)
33 {
34 printf("need a positive integer\\n");
35 return EXIT_FAILURE;
36 }
37 int * arr = arrGen(num);
38 printArray(arr, num);
39 int count;
40 for (count = 0; count < 10; count ++)
41 {
42 int key;
43 if ((count % 2) == 0)
44 { key = arr[rand() % num]; }
45 else
46 { key = rand() % 100000; }
47 printf("search(%d), result = %d\\n", key,
48 binarySearch(arr, num, key));
49 }
50 free (arr);
51 return EXIT_SUCCESS;
52 }
53 int * arrGen(int size)
54 {
55 if (size <= 0) { return NULL; }
56 int * arr = malloc(sizeof(int) * size);
57 if (arr == NULL) { return NULL; }
58 srand(time(NULL)); // set the seed
59 int ind;
```