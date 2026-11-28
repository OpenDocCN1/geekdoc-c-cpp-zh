```
116:         break;
117:         case 2:
118:             pAnimal = new Horse(4, Black);
119:             break;
120:         case 3:
121:             pAnimal = new Fish(5);
122:             break;
123:         default:
124:             fQuit = true;
125:             break;
126:         }
127:         if (fQuit)
128:             break;
129:
130:         pAnimal->speak();
131:         pAnimal->eat();
132:         pAnimal->reproduce();
133:         pAnimal->move();
134:         pAnimal->sleep();
135:         delete pAnimal;
136:         std::cout << "\n";
137:     }
138:     return 0;
139: }
```

Here's sample output from a run of this program:

```
(1) Dog (2) Horse (3) Bird (0) Quit: 1
Animal constructor ...
Mammal constructor ...
Dog constructor ...
Woof!
Dog eating ...
Dog reproducing ...
Dog running ...
Dog snoring ...
Dog destructor ...
Mammal destructor ...
Animal destructor ...
(1) Dog (2) Horse (3) Bird (0) Quit: 0
```

On lines 5–19, the abstract data type Animal is declared. Animal has nonpure virtual accessors for age, which are shared by all Animal objects. It has five pure virtual functions: sleep(), eat(), reproduce(), move(), and speak().

Mammal derives from Animal and is declared on lines 27–35. It adds no data. It overrides reproduce(), however, providing a common form of reproduction for all Mammal objects. Fish must override reproduce() because Fish derives directly from Animal and cannot take advantage of Mammal reproduction.

Mammal classes no longer have to override the reproduce() function, but they are free to do so if they choose (as Dog does on lines 94–95). Fish, Horse, and Dog all override the remaining pure virtual functions so that objects of their type can be instantiated.