Note that with single inheritance (only), the programmer's choices for implementing the classes **Displayed**, **Satellite**, and **Comm_sat** would be limited. A **Comm_sat** could be a **Satellite** or a **Displayed**, but not both (unless **Satellite** was derived from **Displayed** or vice versa). Either alternative involves a loss of flexibility.

# Section 21.3.2

# Multiple Implementation Classes

Why would anyone want a class **Comm_sat**? Contrary to some people's conjectures, the **Satellite** example is real. There really was – and maybe there still is – a program constructed along the lines used to describe multiple implementation inheritance here. It was used to study the design of communication systems involving satellites, ground stations, etc. In fact, **Satellite** was derived from an early notion of a concurrent task. Given such a simulation, we can answer questions about communication traffic flow, determine proper responses to a ground station that is being blocked by a rainstorm, consider tradeoffs between satellite connections and Earth-bound connections, etc.

# 21.3.3 Ambiguity Resolution

Two o base classes may have member functions with the same name. For example: class Satellite {

```
public:

virtual Debug_info get_debug();

// ...

};

class Displayed {

public:
```