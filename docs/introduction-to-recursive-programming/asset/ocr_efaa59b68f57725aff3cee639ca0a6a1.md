# C, Java:

```
1 int sum_first_naturals(int n)
2 {
3    if (n==1)
4       return 1;
5    else
6       return sum_first_naturals(n-1) + n;
7 }
```

# Pascal:

```
1 function sum_first_naturals(n: integer): integer;
2 begin
3    if n=1 then
4       sum_first_naturals := 1
5    else
6       sum_first_naturals := sum_first_naturals(n-1) + n;
7 end;
```

# MATLAB®:

```
1 function result = sum_first_naturals(n)
2    if n==1
3       result = 1;
4    else
5       result = sum_first_naturals(n-1) + n;
6    end
```

# Scala:

```
1 def sum_first_naturals(n: Int): Int = {
2    if (n==1)
3       return 1
4    else
5       return sum_first_naturals(n-1) + n
6 }
```

# Haskell:

```
1 sum_first_naturals 1 = 1
2 sum_first_naturals n = sum_first_naturals (n - 1) + n
```

Figure 1.7 Functions that compute the sum of the first n natural numbers in several programming languages.