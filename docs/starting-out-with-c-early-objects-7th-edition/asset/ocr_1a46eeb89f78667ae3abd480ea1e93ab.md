To demonstrate this class, we will set up an array of dogs with some of the dogs in the array being sheep dogs. To get around the fact that an array cannot hold two different types, we will declare the array to be an array of `Nooal` from Section 15.1 that a pointer to a base class (in this case, `Dog`) can point to derived class objects in this array (`Sheepdog`). We can therefore create an array of pointers to `Dog` and have some of those pointers point to `Dog` objects while others point to `Sheepdog` objects:

```
dog[0] = new sheeppdog;
    dog[1] = new sheeppdog(13, 50);
    dog[2] = new dog(14, 7);
```

Finally, we can use a loop to call the `bark()` member function of each `Dog` object in the array:

```
for (int k = 0; k < n; k++)
    cout << "k = " << k << "\n";
    dog[k]->bark();
```

Because of polymorphism, and because the `bark()` function was declared virtual, the same line of code inside the loop will call the original `bark()` function for `Dog` objects and will call the specialized `bark()` function for a `Sheepdog` object. The complete program is given in Program 15-5.