
![](img/2c3232c7e7bbc3c19011dd22ad42a873_172_0.png)

Figure 10.2 AccountDetailFrame crudely refactored.

This is an extremely crude refactoring of the original code, but at least it separates responsibilities somewhat. The AccountDetailFrame is tied to the GUI (it is a sub-class of Frame) and it still contains business logic. With further refactoring, we can move business logic out, but at the very least, now we can run the method that contained business logic in a test case. It is a positive step forward.

The SymbolSource class is a concrete class that represents the decision to create another Frame and get information from it. However, we named it SymbolSource here because, from the point of view of the AccountDetailFrame, its job is to get symbol information any way it needs to. I wouldn't be surprised to see SymbolSource become an interface, if that decision ever changes.

The steps we took in this example are very common. When we have a refactoring tool, we can easily extract methods on a class and then start to identify groups of methods that can be moved to new classes. A good refactoring tool will only allow you to do an automated extract method refactoring when it is safe. However, that just makes the editing that we do between uses of the tool the most hazardous part of the work. Remember that it is okay to extract methods with poor names or poor structure to get tests in place. Safety first. After the tests are in place, you can make the code much cleaner.

> The Case of the Undetectable Side Effect

## I Need to Make a Change.

### What Methods Should I Test?

We need to make some changes, and we need to write characterization tests (186) to pin down the behavior that is already there. Where should we write them? The simplest answer is to write tests for each method that we change. But is that enough? It can be if the code is simple and easy to understand, but in legacy code, often all bets are off. A change in one place can affect behavior someplace else; unless we have a test in place, we might never know about it.

When I need to make changes in particularly tangled legacy code, I often spend time trying to figure out where I should write my tests. This involves thinking about the change I am going to make, seeing what it will affect, seeing what the affected things will affect, and so on. This type of reasoning is nothing new; people have been doing it since the dawn of the computer age.

Programmers sit down and reason about their programs for many reasons. The funny thing is, we don't talk about it much. We just assume that everyone knows how to do it and that doing it is “just part of being a programmer.” Unfortunately, that doesn't help us much when we are confronted with terribly tangled code that goes far beyond our ability to reason easily about it. We know that we should refactor it to make it more understandable, but then there is that issue of testing again. If we don't have tests, how do we know that we are refactoring correctly?

I wrote the techniques in this chapter to bridge the gap. Often we do have to reason about effects in non-trivial ways to find the best places to test.

## Reasoning About Effects

In the industry, we don't talk about this often, but for every functional change in software, there is some associated chain of effects. For instance, if I change the 3 to 4 in the following C# code, it changes the result of the method when it is called. It could also change the results of methods that call that method, and so on, all the way back to some system boundary. Despite this, many parts of the code won't have different behavior. They won't produce different results because they don't call getBalancePoint() directly or indirectly.

```
int getBalancePoint() {
    const int SCALE_FACTOR = 3;
    int result = startingLoad + (LOAD_FACTOR * residual * SCALE_FACTOR);
    foreach (load in loads) {
        result += load.getPointWeight() * SCALE_FACTOR;
    }
    return result;
}
```

> Sometimes I wish that I had an IDE that would help me see effects in legacy code. I would be able to highlight a piece of code and hit a hotkey. Then the IDE would give me a list of all of the variables and methods that could be impacted when I change the selected code.

> Perhaps someday someone will develop a tool like this. In the meantime, we have to reason about effects without tools. It is a very learnable skill, but it is hard to know when we've gotten it right.

The best way to get a sense of what effect reasoning is like is to look at an example. Here is a Java class that is part of an application that manipulates C++ code. It sounds pretty domain intensive, doesn't it? But domain knowledge doesn't matter when we reason about effects.

Let's try a little exercise. Make a list of all of the things that can be changed after a CppClass object is created that would affect results returned by any of its methods.

```
public class CppClass {
    private String name;
    private List declarations;

    public CppClass(String name, List declarations) {
        this.name = name;
        this.declarations = declarations;
    }

    public int getDeclarationCount() {
        return declarations.size();
    }

    public String getName() {
        return name;
    }
    public Declaration getDeclaration(int index) {
        return ((Declaration)declarations.get(index));
    }
    public String getInterfaceName(int [] indices) {
        String result = "class " + interfaceName + " {\npublic\\n";
        for (int n = 0; n < indices.length; n++) {
            Declaration declaration = (Declaration)(declarations.get(indices[n]));
            result += "Declaration(declarations.get(" + indices[n] + ");"
            result += " + virtualFunction.asAbstract() + \"\n\";
        }
        result += "};\n";
        return result;
    }
}
```

Your list should look something like this:

- 1. Someone could add additional elements to the declarations list after passing it to the constructor. Because the list is held by reference, changes made to it can alter the results of getInterface, getDeclaration, and getDeclarationCount.
- 2. Someone can alter one of the objects held in the declarations list or replace one of its elements, affecting the same methods.

> Some people look at the getName method and suspect that it could return a different value if anyone changes the name string, but in Java, String objects are immutable. You can't change their value after they are created. After a CppClass object is created, getName always returns the same string value.

We make a sketch that shows that changes in declarations have an effect on getDeclarationCount() (see Figure 11.1).

![](img/2c3232c7e7bbc3c19011dd22ad42a873_175_0.png)

Figure 11.1 declarations impacts getDeclarationCount.

This sketch shows that if declarations changes in some way—for instance, if its size grows—getDeclarationCount() can return a different value.
We can make a sketch for getDeclaration(int index) also (see Figure 11.2).
The return values of calls to getDeclaration(int index) can change if something causes declarations to change or if the declarations within it change.
Figure 11.3 shows that similar things impact the getInterface method also.
We can bundle all of these sketches together into a larger sketch (see Figure 11.4).

![](img/2c3232c7e7bbc3c19011dd22ad42a873_176_0.png)

Figure 11.2 declarations and the objects it holds impact getDeclarationCount.

![](img/2c3232c7e7bbc3c19011dd22ad42a873_176_1.png)

Figure 11.3 Things that affect getInterface.

![](img/2c3232c7e7bbc3c19011dd22ad42a873_177_0.png)

Figure 11.4 Combined effect sketch.

There isn't much syntax in these diagrams. I just call them *effect sketches*. The key is to have a separate bubble for each variable that can be affected and each method whose return value can change. Sometimes the variables are on the same object, and sometimes they are on different objects. It doesn't matter: We just make a bubble for the things that will change and draw an arrow to everything whose value can change at runtime because of them.

> If your code is well structured, most of the methods in your software have simple effect structures. In fact, one measure of goodness in software is that rather complicated effects on the outside world are the sum of a much simpler set of effects in the code. Almost anything that you can do to make the effect sketch simpler for a piece of code makes it more understandable and maintainable.

Let's widen our picture of the system that the previous class comes from and look at a bigger effect picture. CppClass objects are created in a class named ClassReader. In fact, we've been able to determine that they are created only in ClassReader.

```
public class ClassReader {
    private boolean inPublicSection = false;
    private CppClass parsedClass;
    private List declarations = new ArrayList();
    private Reader reader;

    public ClassReader(Reader reader) {
        this.reader = reader;
    }
}
```
