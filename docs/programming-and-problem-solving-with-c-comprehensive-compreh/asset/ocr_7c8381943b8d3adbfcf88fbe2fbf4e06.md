and which are reference parameters?

```
```cpp
void ExamPrep (string& name, int age, float& salary, char level)
```
```

+   6. If a function has six parameters, how many arguments must appear in a call to the function?

+   7. What happens if a function assigns a new value to a value parameter? What happens if it assigns a new value to a reference parameter?

+   8. What's wrong with this function prototype?

```
```cpp
void ExamPrep (phone& int, name string, age& int)
```
```

+   9. Arguments can appear in any order as long as they have the correct types and C++ will figure out the correspondence. True or false?

+   10. Define encapsulation.

+   11. For which direction(s) of data flow do you use reference parameters?

+   12. What is wrong with the following function?

```
```cpp
void Square (int& x)
{
x = x * x;
return 0;
}
```
```

+   13. What is wrong with the following function?

```
```cpp
void Power (int x, int y)
{
int result;
result = 1;
while (y > 0)
{
result = result * x;
y--;
}
}
```
```

+   14. What is wrong with the following function?

```
```cpp
void Power (int x, int y, int result)
{
result = 1;
while (y > 0)
{
result = result * x;
y--;
}
}
```
```