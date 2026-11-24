```
count = count + 1;
printf("count = %d, sum = %d\n", count, sum);
}
```

When programs aren't working properly, inserting simple printf statements like this one can help uncover the problem. This process of finding mistakes is called debugging. Though inserting print statements isn't the ideal way to debug, it's the most simple way and recommended for beginners. More will be mentioned about debugging later. In this particular example, the printf is to aid understanding, so that we can see what each variable is equal to at the end of each loop iteration.

Now, consider editing this program so it calculated the sum of the numbers 1, 3, 5, ..., 99. We just change MAX_TERM to 99 and change our loop as follows:

```
while (count <= MAX_TERM) {
 sum = sum + count;
 count = count + 2;
}
```

The key difference here is that count no longer represents how many times the loop has run. Rather, count simply represents the next number to add.

Yet another approach edits the loop as follows:

```
while (2*count-1 <= MAX_TERM) {
 sum = sum + (2*count - 1);
 count = count + 1;
}
```

In this approach, count keeps track of how many times the loop has run, but when we need to access the current term, we use an expression in terms of count (2*count - 1) that equals it.

As previously mentioned, programming problems can be solved in many different ways. It's important to get comfortable manipulating counting variables in loops as shown in these examples so that a programmer can solve different types of problems.

# Sentinel Controlled Loop

Each of the loops we've seen so far is a counting loop. Namely, a variable is used to keep track of how many times the loop has run, and the loop is terminated once it has run a particular number of times.

Now consider a slightly different problem: adding up a list on numbers until 0 is entered. In this problem, 0 is considered the sentinel value, since it represents the trigger for ending the loop. (The loop exits not because it's run a particular number of times, but because some value, known as the sentinel value, has been triggered.)