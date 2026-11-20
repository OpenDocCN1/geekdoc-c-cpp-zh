```
private:
int x;
public:
test(int a)
{
x =a;
}
int get()
{
return x;
}
};
int main()
{
test a(5);
cout<<"Number is: "<<a.get();
return 0;
}
```

Output:

Number is: 5

# HOW TO IMPLEMENT COPY CONSTRUCTOR IN C++?

Understanding Constructors has been a riddle for some. This article will assist you with demystifying the idea of Copy Constructor in C++. Following pointers will be canvassed in this article:

+   * Copy Constructor
+   * Shallow Copy Constructor
+   * Deep Copy Constructor