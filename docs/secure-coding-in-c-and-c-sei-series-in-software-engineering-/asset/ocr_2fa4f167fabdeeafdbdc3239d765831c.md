```
/* Initialize si1 and si2 */

static_assert(
sizeof(long long) >= 2 * sizeof(int),
"Unable to detect overflow after multiplication"
);

long long tmp = (long long)si1 * (long long)si2;

if ( (tmp > INT_MAX) || (tmp < INT_MIN) ) {
/* handle signed overflow */
}
else {
result = (int)tmp;
}
```