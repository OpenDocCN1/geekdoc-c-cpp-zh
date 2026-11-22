With this definition, the constructor accepts three arguments: a stock number and a price as well as an age. Then the constructor implementation might be the following:

```
PetStoreAnimal::PetStoreAnimal(int stock, double price,
                                 int age) : PetStoreItem(stock, price)
{
    petAge = age;
}
```

In this example, the constructor takes three arguments and passes two of them on to the parent class constructor.

Figure 10-22 shows complete, functional PetStoreItem and PetStoreAnimal classes as well as a main() function that does nothing but initialize one PetStoreAnimal object.

```
#include<iostream>
using namespace std;
class PetStoreItem
{
    protected:
        int stockNum;
        double price;
    public:
        PetStoreItem(int, double);
};
PetStoreItem::PetStoreItem(int stock, double pr)
{
    stockNum = stock;
    price = pr;
}
class PetStoreAnimal : public PetStoreItem
{
    protected:
        int petAge;
    public:
        PetStoreAnimal(int, double, int);
};
PetStoreAnimal::PetStoreAnimal(int stock, double price,
                               int age) : PetStoreItem(stock, price)
{
    petAge = age;
}
int main()
{
    PetStoreAnimal aKitten(111, 45.00, 1);
    return 0;
}
```

Figure 10-22 PetStoreItem and PetStoreAnimal classes, and a main() function