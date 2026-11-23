```
return Player::sendInstantMessage(inMessage);
else
return "The player could not be contacted.";
}
```

# Using a Proxy

If a proxy is well written, using it should be no different from using any other object. For the PlayerProxy example, the code that uses the proxy could be completely unaware of its existence. The following function, designed to be called when the Player has won, could be dealing with an actual Player or a PlayerProxy. The code is able to handle both cases in the same way because the proxy ensures a valid result.

```
bool informWinner(const Player* inPlayer)
{
string result;
result = inPlayer->sendInstantMessage("You have won! Play again?");
if (result == "yes") {
cout << inPlayer->getName() << " wants to play again" << endl;
return true;
} else {
// The player said no, or is offline.
cout << inPlayer->getName() << " does not want to play again" << endl;
return false;
}
}
```

# THE ADAPTER PATTERN

The motivation for changing the abstraction given by a class is not always driven by a desire to hide functionality or protect against performance concerns. Sometimes, the underlying abstraction cannot be changed but it doesn't suit the current design. In this case, you can build an adapter or wrapper class. The adapter provides the abstraction that the rest of the code uses and serves as the bridge between the desired abstraction and the actual underlying code. Chapter 12 discusses how the STL uses the adapter pattern to implement containers like stack and queue in terms of other containers, such as deque and list.

# Example: Adapting a Logger Class

For this adapter pattern example, let's assume a very basic Logger class. Methods are shown with their implementations directly in the header file. This is not Best Practice, but is done to save space.

![](bbox=[0.05, 0.83, 0.12, 0.9])

```
#include <string>
#include <iostream>
class Logger
{
public:
static const std::string kLogLevelDebug;
```