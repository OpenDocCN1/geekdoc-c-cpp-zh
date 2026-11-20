Data abstraction is a programming approach in which the interface and implementation are separated.

Take, for example, a television, which you can turn on and off, change the channel, adjust the volume, and add external components such as speakers, DVD players, but you have no idea how it receives signals over the air or through a cable, how it translates them, and finally displays them on the screen.

As a result, we can argue that a television clearly isolates its internal implementation from its exterior interface, allowing you to interact with its interfaces such as the power button, channel changer, and volume control without knowing anything about its internals.

Classes in C++ enable a high level of data abstraction. They expose enough public methods to the outside world to allow them to experiment with the object's functionality and change object data, i.e. state, without having to know how the class is built inside.

Your application, for example, can call the sort() method without knowing what algorithm the function uses to sort the input data. In reality, the actual implementation of the sorting feature may change between library releases, but your function call will still work as long as the interface remains the same.

# Example:

```
#include <iostream>
using namespace std;

int main() {
    cout << "Hello " <<endl;
    return 0;
}
```