```
{
 int i;
 for(i=0; i < 5; i++)
 cout << a[i] << "\n";
 }
```

```
vector :: operator int()
{
 int i, s = 0;
 for(i=0; i < 5; i++)
 s += a[i];
 return s;
 }
```

```
int main(void)
{
 vector v;
 int s;
 cout << "Enter five numbers \n";
 v.get();
 cout << "vector v:\n";
 v.display();
 s = v; // could be written as s = (int) v; as well
 cout << "sum of the vector elements = " << s;
 return 0;
 }
```

# Input-Output:

Enter five numbers
2 3 4 5 7
Vector v:
2
3
4
5
7
sum of the vector elements = 21

# Explanation

In Program 15.14, the class vector contains an array of int type and of size 5 as its member data. Any object of vector type thus comes packaged with the array. The get( ) and display( ) member functions are to accept and display the elements of the member data (array) of an object. Here we need to find the sum of the elements of a vector and we intend to use a statement like s = v, where s is a