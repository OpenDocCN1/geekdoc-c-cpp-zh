```
cout << object.getval() << endl;
cout << object.getval() << endl;
}
```

# 15.4 What will the following program display?

```
#include <iostream>
using namespace std;
class First
{
protected:
int a;
public:
First(int x = 0) { a = x; }
void setval() { a = 2; }
void getval() { return a; }
};
class Second : public First
{
private:
int b;
public:
Second(int y = 3) : b = y { }
void setval() { b = 10; }
};
int main()
{
First object1;
Second object2;
cout << object1.getval() << endl;
cout << object2.getval() << endl;
return 0;
}
```

# 15.5 What will the following program display?

```
#include <iostream>
using namespace std;
class First
{
protected:
int a;
public:
First(int x = 0) { a = x; }
void setval() { a = 2; }
void getval() { return a; }
};
class Second : public First
{
private:
int b;
public:
Second(int y = 3) : b = y { }
void setval() { b = 10; }
};
int main()
{
First object1;
Second object2;
cout << object1.getval() << endl;
cout << object2.getval() << endl;
return 0;
}
```