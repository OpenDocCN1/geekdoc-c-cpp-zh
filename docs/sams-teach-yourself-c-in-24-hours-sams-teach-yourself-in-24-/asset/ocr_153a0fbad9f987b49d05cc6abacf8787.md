# LISTING 20.8 Continued

```
56: break;
57: case 3:
58: ptr = new Horse;
59: break;
60:
61: default:
62: Quit = true;
63: break;
64: }
65: if (fQuit)
66: break;
67:
68: std::cout << "('1) Speak (2) Move: ";
69: std::cin >> method;
70: switch (method)
71: {
72: case 1:
73: pFunc = &AMammal::speak;
74: break;
75: default:
76: pFunc = &AMammal::move;
77: break;
78: }
79:
80: (ptr->*pFunc)();
81: delete ptr;
82: }
83: return 0;
```

The program asks users to choose a type of object and then the behavior (function) to call on that object. Here's one run:

```
(0) Quit (1) Dog (2) Cat (3) Horse: 1
(1) Speak (2) Move: 1
Woof!
(0) Quit (1) Dog (2) Cat (3) Horse: 2
(1) Speak (2) Move: 1
Meow!
(0) Quit (1) Dog (2) Cat (3) Horse: 3
(1) Speak (2) Move: 2
Galloping
(0) Quit (1) Dog (2) Cat (3) Horse: 0
```

On lines 5-14, the abstract data type Mammal is declared with two pure virtual member functions, speak() and move(). Mammal is subclassed into Dog, Cat, and Horse, each of which overrides speak() and move().

The main() function asks the user to choose which type of animal to create, and then a new subclass of Animal is created and assigned to ptr in the switch block on lines 49-63.