```
}
void addition()
{
    c=b.get_a();
}
void display()
{
    cout<<"After Addition"<<endl;
    cout<<"a = "<<c.get_a()<<endl;
    cout<<"b = "<<b<<endl;
    cout<<"c = "<<c<<endl;
}
};
void main()
{
    B obj;
    obj.set_ab();
    obj.addition();
    obj.display();
}
```

# Q28. Create a program that displays an example of single inheritance with protected derivation.

Ans.

```
#include <iostream.h>
class MyBase{
protected:
    int i, j;    /* private to MyBase, but accessible by Myderived */
public:
    setdata(int a, int b) {
        i = a;
        j = b;
    }
    void showdata() {
        cout << "i = " << i << " \n" << "j : " << j << endl;
    }
};
class MyDerived : protected MyBase{    /* Inherit MyBase as protected */
    int k;
public:
    void setdata2() {
        setdata(34, 60);
        k = i * j;
    }
    void showall() {
        cout << "k : " << k << "\n";
        showdata();
    }
};
int main()
{
    MyDerived md;
```