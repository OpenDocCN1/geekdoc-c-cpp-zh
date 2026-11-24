```
```cpp
//************************
// SPECIFICATION File for class Suits
//************************
#include <string>
using namespace std;

class Suits
{
public:
    // Constructors
    Suits();
    Suits(string initString);
    Suits(int initInt);
    // Observers
    string toString() const;
    int toInt() const;
    // Relational operators
    bool operator<(Suits otherSuit) const;
    bool operator==(Suits otherSuit) const;

    enum Suit {CLUBS, DIAMONDS, HEARTS, SPADES};
    private:
    Suit MySuit;
};
```
```

```
```cpp
//************************
// SPECIFICATION File for class Values
//************************
#include <string>
using namespace std;

class Values
{
public:
    // Constructors
    Values();
    Values(string initString);
    Values(int initInt);
    // Observers
    string toString() const;
    int toInt() const;
    // Relational operators
    bool operator<(Values otherValue) const;
    bool operator==(Values otherValue) const;

    enum Value {ACE, TWO, THREE, FOUR, FIVE, SIX, SEVEN,
    EIGHT, NINE, TEN, JACK, QUEEN, KING};
    private:
    Value myValue;
};
```
```

Now let's move up to considering the responsibilities for a Card. We should provide a constructor that takes a value and a suit. We also want to be able to observe both of these members.