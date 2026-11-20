If you do, arrayNew has fewer than three elements:

```
42 55
```

You can also change the number 3 to something larger:

```
int arrayNew[] = Arrays.copyOf(arrayOriginal, 8 );
```

Then arrayNew has more than three elements:

```
42 55 21 0 0 0 0 0
```

The copyOfRange method is even more versatile. If you execute the instructions

```
int arrayOriginal[] = {42, 55, 21, 16, 100, 88};
int arrayNew[] = Arrays.copyOfRange(arrayOriginal, 2, 5);
```

the values in arrayNew are

```
21 16 100
```

# **Sorting an array**

The sort method is a quick way to sort an array in sequence. These statements create an array with 100 random numbers and then sort the array in sequence so that the random numbers are in order:

```
int[] lotto = new int[6];
for (int i = 0; i < 6; i++)
lotto[i] = (int) (Math.random() * 100) + 1;
Arrays.sort(lotto);
```

# **Searching an array**

The binarySearch method is an efficient way to locate an item in an array by its value. Suppose you want to find out whether your lucky number is in the lotto array created in the preceding example. You could just use a for loop, like this:

```
int lucky = 13;
int foundAt = -1;
for (int i = 0; i < lotto.length; i++)
if (lotto[i] == lucky)
foundAt = i;
if (foundAt > -1)
System.out.println("My number came up!");
else
System.out.println("I'm not lucky today.");
```