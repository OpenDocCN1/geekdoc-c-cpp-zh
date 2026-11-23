case, adding one to it cannot possibly produce the correct result because that value is outside the integer range. To fix these problems, what you need to do instead is perform the addition using type double instead of int, as follows:

```
double d = rand() / (double(RAND_MAX) + 1);
```

A similar problem arises in the scaling step. Mathematically, the number of integer values in the inclusive range from low to high is given by the expression

```
high - low + 1
```

That value, however, can overflow the range of an integer if high is a large positive number and low is a negative number with a large absolute magnitude. Thus, to calculate a scaled value s from the normalized value d, you need to perform this calculation in double-precision as well:

```
double s = d * (double(high) - low + 1);
```

Fortunately, the last two steps in the transformation process are relatively straightforward. Given the scaled value s, you can combine the translation and conversion steps in a single statement:

```
return int(floor(low + s));
```

The implementation of randomInteger, at least for the moment, therefore looks like this:

```
int randomInteger(int low, int high) {
    double d = rand() / (double(RAND_MAX) + 1);
    double s = d * (double(high) - low + 1);
    return int(floor(low + s));
}
```

The implementations of randomReal and randomChance are relatively simple, given that you've already had to work out the complexities for randomInteger:

```
double randomReal(double low, double high) {
    double d = rand() / (double(RAND_MAX) + 1);
    double s = d * (high - low);
    return low + s;
}

bool randomChance(double p) {
    return randomReal(0, 1) < p;
}
```