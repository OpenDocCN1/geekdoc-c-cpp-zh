```
30 {
31 MessageBox.Show("Grrrrrr");
32 }
33 }
34 }
```

# Program 10-7 Completed code for the Dog.cs file in the Polymorphism application

```
1 using System;
2 using System.Collections.Generic;
3 using System.Linq;
4 using System.Text;
5 using System.Threading.Tasks;
6 using System.Windows.Forms; // Needed for MessageBox
7
8 namespace Polymorphism
9 {
10 class Dog : Animal
11 {
12 // Field
13 private string _name;
14
15 // Constructor
16 public Dog(string name)
17 : base("Dog")
18 {
19 _name = name;
20 }
21
22 // Name property
23 public string Name
24 {
25 get { return _name; }
26 set { _name = value; }
27 }
28
29 // MakeSound method
30 public override void MakeSound()
31 {
32 MessageBox.Show("Woof! Woof!");
33 }
34 }
35 }
```

# Program 10-8 Completed code for the Cat.cs file in the Polymorphism application

```
1 using System;
2 using System.Collections.Generic;
3 using System.Linq;
4 using System.Text;
5 using System.Threading.Tasks;
6 using System.Windows.Forms; // Needed for MessageBox
7
8 namespace Polymorphism
9 {
10 class Cat : Animal
11 {
12 // Field
13 private string _name;
```