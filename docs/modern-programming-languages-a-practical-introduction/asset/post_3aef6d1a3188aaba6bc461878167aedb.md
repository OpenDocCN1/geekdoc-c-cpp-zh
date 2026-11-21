
terminology is often different, however. Some people refer to `Stack` as a `superclass` and `PeekableStack` as a `subclass` of it. For Java programs, most people refer to `Stack` as a base class and `PeekableStack` as a `derived` class. Those are the terms used in this chapter.

In addition to inheritance, you also get polymorphism, as with interfaces. A reference of type `Stack` can actually refer to an object of the class `PeekableStack`. Why not, since by construction a `PeekableStack` can do anything a `Stack` can do? We can write the following:

```
Stack s1 = new PeekableStack();
PeekableStack s2 = new PeekableStack();
s1.add("drive");
s2.add("cart");
System.out.println(s2.peek());
```

s1 and s2 both refer to objects of the class `PeekableStack`, even though s1 has type `Stack`. Incidentally, because s1's type does not include a peek method, Java will not allow the method call s1.peek(), even though the object s1 refers to at runtime actually does provide such a method. It is the declared type of a variable, not the actual class at runtime, that determines the operations Java will permit.

The implementation of the peek method is inefficient. It works by popping the top item from the stack and then pushing it right back on. There is a reason for doing it this way. In the original `Stack` definition, the reference to the top `Node` on the stack is held in a private field named `top`. Since this field is `private`, no other class can access it—not even `PeekableStack`. So there is no way to peek directly at that top element. If this inefficiency is a serious problem in the application, we could expose the `top` field by changing its visibility declaration from `private` to `protected`. A `protected` definition is visible within the class and within any class that extends that class (and in other classes in the same package—but we will not be looking at Java packages). We can change the definition of `top` in the class `Stack` to this:

```
protected Node top = null;
```

Then we could change the definition of `peek` in the class `PeekableStack` to this:

```
public String peek() {
   return top.getData();
}
```

This illustrates an important and common kind of challenge for program designers using object-oriented languages. Inheritance is a very useful mechanism, but you have to plan ahead for it. You have to anticipate the ways in which a class like Stack might need to be extended, and you have to design for them (with things like protected access where appropriate). Inheritance is a good way to reuse existing code, but the benefit is lost if you have to make a lot of changes to the base class before it can be extended the way you want.

A class that is formed by extending another class can itself be extended. For example, PeekableStack could be extended with yet another method, this time for peeking at the element just below the top one.

```
public class DoublePeekableStack extends PeekableStack {
/**
 * Examine the next-to-top element on the stack,
 * without changing the stack. This should be called
 * only if the stack contains at least two elements.
 * @return the next-to-top String from the stack
 */
public String doublepeek() {
    String s = remove();
    String r = remove();
    add(r);
    add(s);
    return r;
}
}
```

We now have a chain of inheritance; DoublePeekableStack inherits from PeekableStack, which in turn inherits from Stack. In fact, every class but one inherits from some other class, since if you do not include an extends clause, Java provides one implicitly—extends Object. The class Object is the predefined ultimate base class in Java. All other classes extend Object through a chain of one or more steps. From the class Object, all classes inherit a number of useful methods. For example, all classes inherit a method toString() that returns a representation of the object in String form. (Recall that Java coerces any x to type String before concatenating, in an expression such as "It is " + x. If x is a reference, Java uses the toString method of that object to accomplish this coercion. All objects have such a method since all classes inherit one from Object.)

Sometimes you want to inherit some of the methods of a base class, but change others. In Java this can be accomplished by overriding the inherited definitions. There is no special mechanism for this. A definition of a method in a class will override any inherited definition for a method with the same name and type. (Remember that Java does allow method overloading, so you can have several methods with the same name but different types. A new method overrides an inherited method only if both the name and type are identical.)

Each time you use an extends clause, you are adding one link to the chain of inheritance. The word “chain” is not necessarily accurate here, since inheritance more generally forms a tree. Suppose, for example, that you are writing a program with a graphical user interface, and you have these classes named Icon and Label:

```
public class Icon {
  private int x,y;
  private int width,height;
  private Gif image;
  public void move(int newX, int newY) {
    x = newX;
    y = newY;
  }
  public Gif getImage() {
    return image;
  }
}
```

```
public class Label {
  private int x,y;
  private int width,height;
  private String text;
  public void move(int newX, int newY) {
    x = newX;
    y = newY;
  }
  public String getText() {
    return text;
  }
}
```

As you can see, Icon and Label have a lot in common. They have identical instance variables x, y, width, and height, and they have identical move methods. Yet neither one is an extension of the other. An Icon has an image, while a Label has a text string. So you cannot just have public class Icon extends Label or public class Label extends Icon. What you need is a common base class, from which both Label and Icon can inherit their shared implementation.

```
public class Graphic {
  protected int x,y;
  protected int width,height;
  public void move(int newX, int newY) {
    x = newX;
    y = newY;
  }
}
```

```
public class Icon extends Graphic {
private Gif image;
public Gif getImage() {
return image;
}
}
```

```
public class Label extends Graphic {
private String text;
public String getText() {
return text;
}
}
```

The resulting inheritance structure is a tree:

![](img/59c71329d91531d37012d04b9ebf1704_300_0.png)

This use of inheritance should already seem familiar to you, no matter what language you are most comfortable with. That is because all modern languages give the programmer some way to avoid writing the same piece of code over and over again. When, for example, you find yourself writing the same block of code repeatedly, you should think, “I should collect that code into a method that I can call.” Reusing code this way instead of replicating it is almost always a good thing. It saves your time, it reduces errors, it trims down the program size, and (most importantly) it makes the code easier to maintain. Tree-structured inheritance has the same effect at a higher level. When you find yourself writing the same method repeatedly, you should think, “I should collect that method into a class that I can extend.” Of course, it is far better if you can perceive the need for a shared base class early in the design stage, before you actually create a lot of redundant code that needs to be reorganized.

Part of the challenge of object-oriented design is to construct a hierarchy of classes that helps you solve whatever problem you are facing. It is natural, and often very useful, to choose a hierarchy that corresponds to the intuitive real-world categories of things the program will manipulate. For example, a program operating an automatic teller machine might have a base class for cards, which has derived classes for credit cards, debit cards, ATM cards, and so on. Connecting your design to intuitive categories like this is often a good idea, but it can be overdone. One mistake that beginners often make is to ignore the question of how derived classes will extend the functionality of their base classes. For example, suppose you are writing a program that works with geometrical figures. You might leap in with a class hierarchy like this one:
