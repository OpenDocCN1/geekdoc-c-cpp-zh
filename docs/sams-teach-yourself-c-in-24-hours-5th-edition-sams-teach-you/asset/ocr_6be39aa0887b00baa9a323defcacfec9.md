# LISTING 20.2 The Full Text of StaticFunction.cpp

```
#include <iostream>

class Cat
{
public:
    Cat(int newAge = 1):age(newAge){ howManyCats++; }
    virtual ~Cat() { howManyCats--; }
    virtual int getAge() { return age; }
    virtual void setAge(int newAge) { age = newAge; }
    static int getHowMany() { return howManyCats; }
private:
    int age;
    static int howManyCats;
};

int Cat::howManyCats = 0;

void countCats();

int main()
{
    const int maxCats = 5;
    Cat *CatHouse[maxCats];
    int i;
    for (i = 0; i < maxCats; i++)
    {
        CatHouse[i] = new Cat(i);
        countCats();
    }

    for (i = 0; i < maxCats; i++)
    {
        delete CatHouse[i];
        countCats();
    }

    return 0;
}

void countCats()
{
    std::cout << "There are " << Cat::getHowMany()
    << " cats alive!\n";
}
```

The StaticFunction program creates five cats, using the countCats() static function each time to see how many cats exist, as the output demonstrates:

There are 1 cats alive
There are 2 cats alive
There are 3 cats alive
There are 4 cats alive
There are 5 cats alive
There are 4 cats alive
There are 3 cats alive
There are 2 cats alive
There are 1 cats alive
There are 0 cats alive