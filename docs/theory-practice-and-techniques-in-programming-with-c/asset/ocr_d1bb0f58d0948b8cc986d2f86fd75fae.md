```
{

public:

int m_value;

Something() { m_value = 0; }

void resetValue() { m_value = 0; }
void setValue(int value) { m_value = value; }

int getValue() const; // note addition of const keyword here
};
```

```
int Something::getValue() const // and here
{
return m_value;
}
```

Futhermore, any const member function that attempts to change a member vari-
able or call a non-const member function will cause a compiler error to occur. For example:

```
class Something
{

public:

int m_value ;

void resetValue() const { m_value = 0; } // compile error, const functions
can't change member variables.
```