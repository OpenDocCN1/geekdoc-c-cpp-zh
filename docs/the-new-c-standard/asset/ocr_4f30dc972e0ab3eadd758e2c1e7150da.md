# EXAMPLE 3 The declaration

```
int (*fpfi(int (*)(long), int))(int, ...);
```

declares a function **fpfi** that returns a pointer to a function returning an **int**. The function **fpfi** has two parameters: a pointer to a function returning an **int** (with one parameter of type **long int**), and an **int**. The pointer returned by **fpfi** points to a function that has one **int** parameter and accepts zero or more additional arguments of any type.

# Commentary

# The declaration

```
int (* (*+fpfi(int (*)(long), int))(int, ...))(void);
```

declares a function **fpfi** that returns a pointer to a function returning a pointer to a function returning an **int** involves parenthesizing part of the existing declaration and adding information on the parameters (in this case **(void)**).

125) If both function types are “old style”, parameter types are not compared.

# Commentary

For old style function types there is no parameter information to compare (technically there is information available in one case, when one is a definition; however, the standard considers this information to be local to the function body).

# C++

The C++ Standard does not support _old style_ function types.

# Other Languages

Some languages do not specify whether declarations of the same function should be compared for compatibility.

# EXAMPLE 4 The following prototype has a variably modified parameter.

```
void addscalar(int n, int m,
double a[n][n*m+300], double x);
int main()
{
double b[4][308];
addscalar(4, 2, b, 2.17);
return 0;
}
void addscalar(int n, int m,
double a[n][n*m+300], double x)
{
for (int i = 0; i < n; i++)
for (int j = 0, k = n*m+300; j < k; j++)
// a is a pointer to a VLA with n*m+300 elements
a[i][j] += x;
}
```

# C90

Support for variably modified types is new in C99.

# C++

Support for variably modified types is new in C99 and is not specified in the C++ Standard.