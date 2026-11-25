# LISTING 17.3 Continued

```
40: case 0:
41: fQuit = true;
42: break;
43: case 1:
44: ptr = new Dog;
45: break;
46: case 2:
47: ptr = new Cat;
48: break;
49: default:
50: ptr = new Mammal;
51: break;
52: }
53: if (fQuit)
54: {
55: break;
56: }
57: ptrFunction(ptr);
58: refFunction(*ptr);
59: valueFunction(*ptr);
60: }
61: return 0;
62: }
63: void valueFunction(Mammal mammalValue) // This function is called last
64: {
65: mammalValue.speak();
66: }
67: void ptrFunction (Mammal *pMammal)
68: {
69: pMammal->speak();
70: }
71: void refFunction (Mammal &rMammal)
72: {
73: rMammal.speak();
74: }
```

Here's a sample run and the corresponding output:

```
(1) dog (2) cat (0) quit: 1
Woof!
Woof!
Woof!
Mammal speak!
(1) dog (2) cat (0) quit: 2
Woof!
Woof!
Mammal speak!
(1) dog (2) cat (0)Quit: 0
```

On lines 3-23, stripped-down versions of the Mammal, Dog, and Cat classes are declared. Three functions are declared: ptrFunction(), refFunction(), and valueFunction(). They take a pointer to a Mammal, a Mammal reference, and a