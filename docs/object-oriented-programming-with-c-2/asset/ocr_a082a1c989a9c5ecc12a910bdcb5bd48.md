```
{
    cout << " Item Code = " << itemcode << "\\n";
    cout << " No. of Items = " << noi << "\\n";
    cout << " Unit Price = " << unitprice << "\\n";
}
};
```

```
class item2
{
    private:
    int itemcode;
    float totprice;

    public:
    item2(int i = 0, float t = 0)
    {
        itemcode = i;
        totprice = t;
    }

    item2(item1 t)
    {
        itemcode = t.get_itemcode();
        totprice = t.get_noi() * t.get_unitprice();
    }

    void display()
    {
        cout << "Item Code " << itemcode << "\\n";
        cout << "Total Price = " << totprice << "\\n";
    }
};
```

```
int main(void)
{
    item1 t1(121, 8, 23.45);
    item2 t2;

    cout << "t1: \\n";
    t1.display();
    t2 = t1;
    cout << "t2: \\n";
    t2.display();

    return 0;
}
```