Click here to view code image

```
while ( c = getchar () != EOF )
if ( ... & 0xF == y )
...
```

In the first example, the value returned by `getchar` is compared against the value `EOF` first. This is because the inequality test has higher precedence than the assignment operator. The value that is therefore assigned to `c` is the TRUE/FALSE result of the test: 1 if the value returned by `getchar` is not equal to `EOF`, and 0 otherwise. In the second example, the integer constant `0xF` is compared against `y` first because the equality test has higher precedence than any of the bitwise operators. The result of this test (0 or 1) is then ANDed with the value of `x`.

# 5. Confusing a character constant and a character string.

In the statement

```
text = 'a';
```

a single character is assigned to `text`. In the statement

```
text = "a";
```

a pointer to the character string "a" is assigned to `text`. Whereas, in the first case, `text` is normally declared to be a `char` variable, in the second case, it should be declared to be of type "pointer to char".

# 6. Using the wrong bounds for an array.

# Example

```
int a[100], i, sum = 0;
...
for ( i = 1; i <= 100; ++i )
sum += a[i];
```

Valid subscripts of an array range from 0 through the number of elements minus one. Therefore, the preceding loop is incorrect because the last valid subscript of `a` is 99 and not 100. The writer of this statement also probably intended to start with the first element of the array; therefore, `i` should have been initially set to 0.

# 7. Forgetting to reserve an extra location in an array for the terminating null character of a string.

Remember to declare character arrays so that they are large enough to contain the terminating null character. For example, the character string "hello" would require six locations in a character array if you wanted to store a null at the end.