technique is to put the implementations in a separate file, often with an .inl extension, and then #include that file as the last line in the class template header file. The following program shows a class template that wraps a reference to an object and adds get and set semantics to it. Here is the SimpleTemplate.h header file:

```
template <typename T>
class SimpleTemplate
{
public:
    SimpleTemplate(T& object);

    const T& get() const;
    void set(const T& object);

private:
    T& mObject;
};
```

```
template <typename T>
SimpleTemplate<T>::SimpleTemplate(T& object) : mObject(object)
{
}
```

```
template <typename T>
const T& SimpleTemplate<T>::get() const
{
    return mObject;
}
```

```
template <typename T>
void SimpleTemplate<T>::set(const T& object)
{
    mObject = object;
}
```

The code can be tested as follows:

```
#include <iostream>
#include <string>
#include "SimpleTemplate.h"

using namespace std;

int main()
{
    // Try wrapping an integer.
    int i = 7;
    SimpleTemplate<int> intWrapper(i);
    i = 2;
    cout << "wrapped value is " << intWrapper.get() << endl;

    // Try wrapping a string.
    string str = "test";
    SimpleTemplate<string> stringWrapper(str);
}
```