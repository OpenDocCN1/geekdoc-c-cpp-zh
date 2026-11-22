```
```cpp
demo (int x)
{
    num = x;
}
demo operator +(int)
{
    demo temp;
    temp.num = num;
    num ++;
    return temp;
}
demo operator ++()
{
    demo temp;
    num ++;
    temp.num = num;
    return temp;
}
void show(char*s)
{
    cout << "NUM OF OBJECT" << s << " = " << num << endl;
}
};
void main ()
{
    clscr ();
    demo d1(30),d2,d3;
    d2 = d1 ++;
    d3 = ++ d1;
    d1.show("d1");
    d2.show("d2");
    d3.show("d3");
    getch();
}
```
```

OUTPUT :
NUM OF OBJECTd1 = 32
NUM OF OBJECTd2 = 30
NUM OF OBJECTd3 = 32