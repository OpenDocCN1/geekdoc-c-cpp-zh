# LISTING 20.2 The Full Text of StaticFunction.cpp

```
1: #include <iostream>
2: 
3: class Cat
4: {
5: public:
6:     Cat(int newAge = 1):age(newAge){ howManyCats++; }
7:     virtual ~Cat() { howManyCats--; }
8:     virtual int getAge() { return age; }
9:     virtual void setAge(int newAge) { age = newAge; }
10:    static int getHowMany() { return howManyCats; }
11: 
12: private:
13:     int age;
14:     static int howManyCats;
15: };
16: 
17: int Cat::howManyCats = 0;
18: 
19: void countCats();
20: 
21: int main()
22: {
23:     const int maxCats = 5;
24:     Cat *catHouse[maxCats];
25:     int i;
26:     for (i = 0; i < maxCats; i++)
27:     {
28:         catHouse[i] = new Cat(i);
29:         countCats();
30:     }
31: 
32:     for (i = 0; i < maxCats; i++)
33:     {
34:         delete catHouse[i];
35:         countCats();
36:     }
37: 
38:     return 0;
39: }
40: 
41: void countCats()
42: {
43:     std::cout << "There are " << Cat::getHowMany()
44:         << " cats alive\n";
45: }
```

The StaticFunction program creates five cats, using the countCats() static function each time to see how many cats exist, as the output demonstrates:

```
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
```