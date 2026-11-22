```
vector vector :: operator * (int x)
{
 vector v;
 int i;

 for(i = 0; i < 5; i++)
 v.a[i] = a[i] * x;
 return v;
}
```

```
vector operator * (int x, vector& v)
{
 int i;
 vector t;

 for(i = 0; i < 5; i++)
 t.a[i] = v. a[i] * x;
 return t;
}
```

```
int main(void)
{
 vector v1;

 cout << "Enter five numbers for vector v1 \\n";

 v1.get();
 cout << "\\nvector v1: \\n";
 v1.display();

 vector v2;
 v2 = v1 * 5;
 cout << "\\nvector v2: \\n";
 v2.display();
 vector v3 = 4 * v1;
 cout << "\\nvector v3: \\n";
 v3.display();

 return 0;
}
```

# Input-Output:

Enter five numbers for vector v1

1 2 3 4 5

vector v1:

1
2
3
4
5