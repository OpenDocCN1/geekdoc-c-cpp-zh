Empirically, the second argument turns out to be the dominant factor. This can be verified by splitting the numbers unevenly; the program's running time improves if the ranges are split at a value slightly above finish/2. For example, when finish is 2,000,000, splitting at 1,100,000 improves the speedup to 1.69.
The problem with improving the load balance by adjusting the split point is the difficulty of identifying a good value. For the particular problem of counting prime numbers, there is a clever trick that easily gives good load balance. The idea is to give both threads numbers throughout the entire range; give the first thread numbers of the form 3 + 4k and the second thread numbers of the form 5 + 4k (i.e., start the first thread at 3, start the second thread at 5, and increment by 4 instead of 2 to get the next number. This simple change eliminates the need for tuning the load balance and brings the speedup to 1.86. (One note about this trick: It does not work for odd numbers of threads. For example, applying it with three threads would split the numbers into the forms 3 + 6k, 5 + 6k, and 7 + 6k, but all numbers of the first form are multiples of 3, which are tested very quickly.)
The main part of the module concludes with the corrected load balance, which gives a speedup of 1.86.

# 4.2.4 FOLLOWUP ASSIGNMENT

As an exercise related to this module, students were given a homework assignment based on another variation of prime counting. Instead of determining the primality of n by testing all integers from 2 to √n, it is sufficient to just test the primes in this range. Figure 4.10 shows the body of a Java function isPrime based on this idea. The variable primes is an ArrayList containing the primes discovered thus far; this list is built as the primes are discovered (by code outside isPrime. Comparison with Figure 4.9 shows that the two methods are quite similar. Avoiding the extra divisor tests yields a large saving; however, the students are given a sequential program utilizing this approach that is actually faster than the best parallelized version based on the previous method.

The students' task was to parallelize this new program, with the suggestion that they sequentially compute the primes up to √final. They were also asked in a

```
long limit = (long) Math.sqrt(num);
long val;
long i = 1; //prime to test; start at 1 since 2 is first and num is odd
while ((i < primes.size()) && ((val = primes.get(i)) <= limit)) {
    if (num % val == 0)
        return false;
    i++;
}
return true;
```

# FIGURE 4.10

Body of isPrime method that uses previously identified primes as possible divisors. This code also appears in [1].