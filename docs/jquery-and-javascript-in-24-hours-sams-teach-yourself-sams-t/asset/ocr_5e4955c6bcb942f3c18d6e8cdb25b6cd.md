A well-designed, event-driven system need not have a central coordinator. One can imagine the sensors all independently receiving and sending message objects to one another, setting parameters, taking readings, and monitoring the house. When a fault is detected, an Alarm object is created that logs the problem—such as by sending a message to the Log object—and takes the appropriate action.

# Event Loops

To simulate such an event-driven system, your program needs to create an event loop. An event loop is typically an infinite loop such as while(true) that gets messages from the operating system (mouse clicks, keyboard presses, and so on) and dispatches them one at a time, returning to the loop until an exit condition is satisfied. The SimpleEvent program in Listing 22.1 implements a rudimentary event loop.

# LISTING 22.1 The Full Text of SimpleEvent.cpp

```
1: #include <iostream>
2:
3: class Condition
4: {
5: public:
6:   Condition() { }
7:   virtual ~Condition() {}
8:   virtual void log() = 0;
9: };
10:
11: class Normal : public Condition
12: {
13: public:
14:   Normal() { log(); }
15:   virtual ~Normal() {}
16:   virtual void log()
17:   { std::cout << "Logging normal conditions ...\n"; }
18: };
19:
20: class Error : public Condition
21: {
22: public:
23:   Error() { log(); }
24:   virtual ~Error() {}
25:   virtual void log() { std::cout << "Logging error!\n"; }
26: };
27:
28: class Alarm : public Condition
29: {
```