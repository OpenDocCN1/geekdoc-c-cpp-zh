```
11:     Human(string humansName = "Adam", int humansAge = 25)
12:         :name(humansName), age(humansAge)
13:     {
14:         cout << "Constructed a human called " << name;
15:         cout << ", " << age << " years old" << endl;
16:     }
17: };
18:
19: int main()
20: {
21:     Human adam;
22:     Human eve("Eve", 18);
23:
24:     return 0;
25: }
```

# Output

Constructed a human called Adam, 25 years old
Constructed a human called Eve, 18 years old

# Analysis

The constructor with initialization lists appears in Lines 11 through 16, where you can also see that the parameters have been given default values Adam for name and 25 for age. Hence, when an instance of the class Human called adam is created in Line 21, without arguments, its members are automatically assigned the default values. eve, is supplied with arguments on Line 22; these become values that are assigned to Human::name and Human::age during construction.

# Note

It is possible to define a constructor as a constant expression, too, by using the keyword constexpr. In special cases where such a construct would be useful from a performance point of view, you could use it at the constructor declaration:

```
class Sample
{
    const char* someString;
public:
    constexpr Sample(const char* input)
        :someString(input)
    {   // constructor code
    }
};
```