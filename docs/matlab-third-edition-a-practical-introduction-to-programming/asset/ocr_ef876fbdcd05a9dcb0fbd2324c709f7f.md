```
>> isint(4)
ans -
1
>> isint(4.9999)
ans -
0
>> isint(4.9999999999999999999999999999)
ans -
1
```

33. A Pythagorean triple is a set of positive integers (a, b, c) such that a² + b² = c². Write a function ispythag that will receive three positive integers (a, b, c – in that order) and will return logical 1 for **true** if they form a Pythagorean triple or 0 for **false** if not.

34. A function can return a vector as a result. Write a function vecout that will receive one integer argument and will return a vector that increments from the value of the input argument to its value plus 5, using the colon operator. For example,

```
>> vecout(4)
ans -
4 5 6 7 8 9
```

35. Write a function repvec that receives a vector and the number of times each element is to be duplicated. The function should then return the resulting vector. Do this problem using built-in functions only. Here are some examples of calling the function:

```
>> repvec(5:-1:1,2)
ans -
5 5 4 4 3 3 2 2 1 1
>> repvec([0 1 0],3)
ans -
0 0 0 0 1 1 1 0 0 0
```

36. Write a function that is called pickone which will receive one input argument x, which is a vector, and will return one random element from the vector. For example,

```
>> disp(pickone(-2:0))
-1
>> help pickone
pickone(x) returns a random element from vector x
```

37. The cost of manufacturing n units (where n is an integer) of a particular product at a factory is given by the equation:

```
C(n) = 5n² – 44n + 11
```