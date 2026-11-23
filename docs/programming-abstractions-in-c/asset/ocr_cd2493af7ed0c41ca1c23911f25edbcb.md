{ 1, 3, 4, 5 }, there are two different ways to produce the target value 5:

+   - Select the 1 and the 4
+   - Select just the 5

By contrast, there is no way to partition the set { 1, 3, 4, 5 } to get 11.

Write a function

```
int countSubsetSumWays(Set<int> & set, int target);
```

that returns the number of ways in which you can produce the target value by choosing a subset of the specified set. For example, suppose that sampleSet has been initialized as follows:

```
Set<int> sampleSet;
sampleSet += 1, 3, 4, 5;
```

Given this definition of sampleSet, calling

```
countSubsetSumWays(sampleSet, 5);
```

should return 2 (there are two ways to make 5), and calling

```
countSubsetSumWays(sampleSet, 11)
```

should return 0 (there are no ways to make 11).

+   5. Write a program EmbeddedWords that finds all English words that can be formed by taking some subset of letters in order from a given starting word. For example, given the starting word happy, you can certainly produce the words a, ha, hap, and happy, in which the letters appear consecutively. You can also produce the words hay and ay, because those letters appear in happy in the correct left-to-right order. You cannot, however, produce the words pa or pap because the letters—even though they appear in the word—don't appear in the correct order. A sample run of the program might look like this:

![](bbox=[0.234, 0.683, 0.646, 0.803])