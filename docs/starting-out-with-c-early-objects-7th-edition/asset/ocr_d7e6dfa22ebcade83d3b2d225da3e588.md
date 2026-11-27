```
34: Person *getParent(list k){
35: }
36:
37: ///////////////////////////////////
38: //*Create a child with specified name and gender, and *
39: //* Add the new child to the list of children for this person *
40: ////////////////////////////////////
41: void Person::addChild(string name, gender g){
42:
43: Person *child = new Person(name, g);
44: child->addParent(this); // I am a parent of this child
45: children.push_back(child); // This is one of my children
46: return child;
47: }
48:
49: ///////////////////////////////////
50: //* Add a child to the list of children for this person *
51: ////////////////////////////////////
52: void Person::addChild(Person* child){
53:
54: child->addParent(this); // I am a parent of this child
55: children.push_back(child); // This is one of my children
56: return child;
57: }
58:
59: ///////////////////////////////////
60: //* Returns a pointer to the specified parent *
61: ////////////////////////////////////
62: Person *Person::getParent(list k)
63:
64: {
65: if (X < 0 ] [ k > parents.size())
66: }
```