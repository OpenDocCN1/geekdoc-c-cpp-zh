```
MyInt(int i) : m_i(i) {
MyInt operator+(const MyString& rhs) const;
int getInt() const { return m_i; }
protected:
int m_i;
};
class MyString
{
public:
MyString(std::string str) : m_str(str) {}
MyString operator+(const MyInt& rhs) const;
const std::string& getString() const { return m_str; }
protected:
std::string m_str;
};
```

Code snippet from TypeInference\TypeInference.b

The implementation is as follows. This code uses two other new features of C++11: stoi() and to_string(), both of them are discussed in the “Numeric Conversions” section in Chapter 14:

![](bbox=[0.03, 0.46, 0.08, 0.5])

```
MyInt MyInt::operator+(const MyString& rhs) const
{
return m_i + stoi(rhs.getString());
}
MyString MyString::operator+(const MyInt& rhs) const
{
string str = m_str;
str.append(to_string(rhs.getInt()));
return str;
}
```

Code snippet from TypeInference\TypeInference.cpp

With this implementation you will get a different result depending on the order of the arguments to the addition operator. For example:

![](bbox=[0.03, 0.72, 0.08, 0.76])

```
MyInt i (4);
MyString str("5*");
MyInt a = i + str;
MyString b = str + i;
```

Code snippet from TypeInference\TypeInference.cpp

In this case, the type of variable a should be MyInt and the type of variable b should be MyString.