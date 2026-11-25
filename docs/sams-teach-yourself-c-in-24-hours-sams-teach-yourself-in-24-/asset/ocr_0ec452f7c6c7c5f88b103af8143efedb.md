Classes also make code more reliable. The tasks a program requires are packaged with the data necessary to get that work done. By thinking of a program as a set of objects that each have specific tasks to perform, the work is spread out and organized. When problems crop up, it's easier to determine the class where the error occurs.

# Q&A

+   Q. If using a const function to change a class causes a compiler error, why shouldn't I just leave out the word const and be sure to avoid errors?

+   A. If your function logically shouldn't change the class, using the keyword const is a good way to enlist the compiler in helping you find silly mistakes. For example, consider what happens if the getSpeed( ) function has this line

```
if (speed == 100) std::cout << "Maximum speech reached\n";
```

+   This code contains an error that the compiler will catch if the getSpeed( ) function is declared const. The statement, which is supposed to check whether speed equals 100, accidentally assigns the value 100 to the member variable. Because the assignment changes the class in a constant function, the compiler can find the error.

This kind of mistake can be tough to find simply by scanning the code—the eye often sees only what it expects to see. More important, the program might appear to run correctly, but speed has now been set to a bogus number.

+   Q. How did grasshopper ice cream get its name, considering the fact that insects would be disgusting dessert ingredients?

+   A. The term grasshopper has been used to describe several different green foods and liquids, including desserts, pies, and cocktails. If you go to a bar and order a grasshopper, you get a deep-green drink flavored by crème de menthe, crème de cacao, and fresh cream.

A grasshopper pie is made with Oreo cookies, melted marshmallows, crème de menthe, crème de cacao, and whipped cream.

Grasshopper milkshakes and ice cream are made with crème de menthe-flavored mint ice cream.

The origin for all these grasshoppers is Tujaque's, the second-oldest restaurant in New Orleans and the place the cocktail was first mixed. When Philibert