iteration-statement. For example: void find_prime(vector<string>& v)

```
{
for (int i = 0; i!=v.size e(); ++i) {
if (!prime(v[i]) continue;
return v[i];
}
}
```

After a continue, the increment part of the loop (if any) is executed, followed by the loop condition (if any). So find_prime() could equivalently have been written as: void find_prime(vector<string>& v)

```
{
for (int i = 0; i!=v.size e(); ++i) {
if (!prime(v[i]) {
ptg10564057
return v[i];
}
}
}
```

# 9.6 goto Statements

C++ possesses the infamous goto:

```
goto identifier ;
```