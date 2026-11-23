```
// a new entry when it's not yet in the map. See Chapter 12.
if (sListenerMap.find(inMessage) == sListenerMap.end())
    return;
for (auto iter = sListenerMap[inMessage].begin();
     iter != sListenerMap[inMessage].end(); ++iter) {
    (*iter)->handleMessage(inMessage);
}
```

Code snippet from Observer\\EventRegistry.cpp

# Using an Observer

Following is a very simple unit test that demonstrates how to use the *publish and subscribe* technique. The class TestListener subscribes to message 0 in its constructor. Subscribing to a message in a constructor is a common pattern for objects that are Listeners. The class contains two flags that keep track of whether message 0 was successfully received, and whether any unknown messages were received. If message 0 was received and no unknowns were received, the test passes.

```
class TestListener : public Listener
{
    public:
        TestListener();
        void handleMessage(int inMessage);
        bool bMessage0Received;
        bool bUnknownMessageReceived;
};
```

Code snippet from Observer\\TestListener.h

```
TestListener::TestListener() :
    bMessage0Received(false),
    bUnknownMessageReceived(false)
{
    // Subscribe to event 0.
    EventRegistry::registerListener(0, this);
}

void TestListener::handleMessage(int inMessage)
{
    switch (inMessage) {
    case 0:
        bMessage0Received = true;
        break;
    default:
        bUnknownMessageReceived = true;
        break;
    }
}
```

Code snippet from Observer\\TestListener.cpp