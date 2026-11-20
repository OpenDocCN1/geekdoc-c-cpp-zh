An int is a number between -2,147,483,648 and 2,147,483,647. Notice that the number reaches one more negative than positive; we will see why in a moment. A uint or an unsigned int is a number from 0 to 4,294,967,295. To get these numbers, the last bit is the only one that controls the sign of the number.

So the regular math operators work as we'd expect, but we get an interesting behavior when we reach the limit of these numbers.

```
```
int max = 2147483647;
Debug.Log(max);
// 2147483647
```
```

```
```
max += 1;
Debug.Log(max);
// -2147483648
```
```

Normally, you might expect c to print out 2147483648; however, we get -2147483648, a negative number. There's also an unsigned version of int called the uint where the u means unsigned.

```
```
uint umax = 4294967295;
Debug.Log(umax);
// 4294967295
```
```

```
```
umax += 1;
Debug.Log(umax);
// 0
```
```

The increment of 1 on the unsigned int starting at 4294967295 results with 0. When umax is assigned 4294967295, you can imagine 32 1s filling up the 32-bit number. When we add 1, they're rolled over and the result turns into 32 0s instead. Therefore, the numbers in the computer, because they are binary, act weird. This is a simple awkward fact of computing. In a small example, rather than looking at 32 numbers, we'll look at just a few digits.

A 4-bit number, 0000, sometimes called a nibble, starts off as a collection of four digits. If we add 1, we get the following result 0001, which is then pushed to the left; when we add another 1, we get 0010 to get 2. Remember that the second digit is 2.

Adding another 1, we get 0011 to get 1 + 2 or 2^0 + 2^1, so we have 3. By adding another 1, we get 0100; the first two numbers are reset and the 1 is pushed to the left again, so we have 4. Adding another 1, we get 0101 to get 1 + 4. To continue we add another 1 and we get 0110; then we add another 1 and we get 0111 or 1 + 2 + 4 to get 7.

Finally, by adding another 1, we get 1000, which is the last digit for 8. The process continues until we have 1111, and following the pattern of adding another 1 will push the 1 to the right, but there's no space left, so we get 0000. The 4-bit number has rolled over. With a 4-bit number, we get a range from 0 to 15. If we have a signed 4-bit number, we get a range from -7 to 7.

This whole business of counting with 2^0 + 2^1 + 2^2 + ... was invented in 1679. A mathematician named Gottfried Wilhelm von Leibniz concocted the system. He also happened to invent calculus, so if you're having trouble in math class, you can blame Gottfried.

Though without him we wouldn't have computers. After he created the system, he said, “When numbers are reduced to 0 and 1, a beautiful order prevails everywhere.” Indeed, computers have led to many beautiful things.

The system works for larger numbers. In the case of a 32-bit number, we'd be counting till we hit the 4294967296 number before we roll the number. When we use a signed number, we lose either the first or last digit to store the sign, either + or -. Technically, it's a 31-bit number with a sign whose