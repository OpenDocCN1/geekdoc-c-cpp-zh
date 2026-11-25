```
57: {
58:     Mammal *array[numAnimalTypes];
59:     Mammal *ptr;
60:
61:     int choice, i;
62:     for (i = 0; i < numAnimalTypes; i++)
63:     {
64:         std::cout << " (1) dog (2) cat (3) mammal: ";
65:         std::cin >> choice;
66:         switch (choice)
67:         {
68:         case DOG:
69:             ptr = new Dog;
70:             break;
71:         case CAT:
72:             ptr = new Cat;
73:             break;
74:         default:
75:             ptr = new Mammal;
76:             break;
77:         }
78:         array[i] = ptr;
79:     }
80:
81:     Mammal *otherArray[numAnimalTypes];
82:     for (i = 0; i < numAnimalTypes; i++)
83:     {
84:         array[i]->speak();
85:         otherArray[i] = array[i]->clone();
86:     }
87:
88:     for (i = 0; i < numAnimalTypes; i++)
89:     {
90:         otherArray[i]->speak();
91:         return 0;
92:     }
```

The following output demonstrates one run of the program:

+   1: (1 dog (2 cat (3) mammal: 1
+   2: Mammal constructor...
+   3: Dog constructor...
+   4: (1 dog (2 cat (3) mammal: 2
+   5: Mammal constructor...
+   6: (1 dog (2 cat (3) mammal: 2
+   7: Cat constructor...
+   8: (1 dog (2 cat (3) mammal: 9
+   9: Woof!
+   10: Mammal copy constructor...
+   11: Cat copy constructor...
+   12: Meow!
+   13: Mammal copy constructor...
+   14: Cat copy constructor...
+   15: Mammal speak!
+   16: Mammal copy constructor...
+   17: Woof!
+   18: Meow!
+   19: Mammal speak!