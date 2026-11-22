# Q4. What is the output of the following program?

```
#include <iostream.h>
class MyClass {
    char name;
public:
    MyClass(char c) {
        name = c;
        cout << "Constructor of MyClass";
        cout << name << endl;
    }
    ~MyClass() {
        cout << "Destructor of MyClass" << name << endl;
    }
};
Class myMethod()
{
    MyClass temp('B');
    return temp;
}
int main()
{
    MyClass ob('A');
    myMethod();
    return 0;
}
```

Ans. Output of the preceding program is as follows:

+   Constructor of MyClassA
+   Constructor of MyClassB
+   Destructor of MyClassB
+   Destructor of MyClassB

# Q5. What is the output of the following program?

```
#include <iostream.h>
#include <string.h>
class MyString {
    char *p;
    int len;
public:
    MyString(char *ptr);
    ~MyString();
    void show();
};
MyString::MyString(char *ptr)
{
    len = strlen(ptr);
    p = new char [len+1];
    strcpy(p, ptr);
}
MyString::~MyString()
{
    cout << "Releasing allocated memory\n";
    delete [] p;
}
```