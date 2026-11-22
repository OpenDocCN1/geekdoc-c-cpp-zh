```
void display() const
{
    cout << " a = " << a << "\n";
}
void update()
{
    a += 5;
}
void show()
{
    cout << " a = " << a << "\n";
}
}
```

```
int main(void)
{
    const temp t(10);
    clrscr();
    t.display();
    t.update(); // generates warning error, but still executes
    t.show(); // // generates warning error, but still executes
    getch();
    return 0;
}
```

**Input-Output:**
a = 10
a = 15

# Explanation

In Program 13.19, class temp is defined with an integer member data a, a constructor with a default argument, a const member function display() and two non-const member functions update() and show(). The purpose of display() is to display the value of the member data. The intentions behind the non-const member functions update() and show() are to try to increment the member data value by five and show the member data value on the screen respectively.

In the main(), t is declared to be a const object of temp type with an initial value 10. Since the constructor gets executed the member data a gets set to 10. (Note that a const object can have its member data filled with values only with constructors). The call to display() a.st.display(); displays the member data value of t. Since display() is a const member function, it has no problem in accessing the member data value of t. The non-const member function update() is then invoked as t.update(); which is a violation of the semantic rules governing accessing of const objects and it results in a warning error. This is true even in the case of show(), even though it just tries to display the member data value.