```
88:  virtual void sleep() const
89:  {
90:      std::cout << "Dog snoring ...\n";
91:  }
92:  virtual void eat() const
93:  {
94:      std::cout << "Dog eating ...\n";
95:  }
96:  virtual void move() const
97:  {
98:      std::cout << "Dog running...\n";
99:  }
100: virtual void reproduce() const
101: {
102:     { std::cout << "Dogs reproducing ...\n"; }
103: }
104:
105: protected:
106:
107:     COLOR color;
108:
109: };
110:
111: int main()
112: {
113:     Animal *pAnimal = 0;
114:     int choice;
115:     bool fQuit = false;
116:
117:     while (1)
118:     {
119:         std::cout << "(1) Dog (2) Horse (3) Fish (0) Quit: ";
120:         std::cin >> choice;
121:
122:         switch (choice)
123:         {
124:             case 1:
125:                 pAnimal = new Dog(5, Brown);
126:                 break;
127:             case 2:
128:                 pAnimal = new Horse(4, Black);
129:                 break;
130:             pAnimal->speak();
131:             pAnimal->eat();
132:             pAnimal->reproduce();
133:             pAnimal->move();
134:             pAnimal->sleep();

```