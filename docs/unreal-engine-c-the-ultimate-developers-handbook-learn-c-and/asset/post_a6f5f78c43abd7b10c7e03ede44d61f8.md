
![](img/a1b5599f48baeb859393ce93e4e978a5_48_0.png)

Figure 1.25: Right Triangle with Sides and Corners Labeled

Now imagine that we have a vector starting at b and ending at c. The length, or magnitude, of this vector is A. Imagine also that we have a vector starting at b and ending at a. The magnitude of this vector is C. Finally, imagine that we have a vector starting at a and ending at c. This vector has magnitude B. If C is the length of the vector from b to a, then this vector's component representation is (C, 0). Likewise, if B is the length of the vector from a to c, then this vector's component representation is (0, B). If we use vector (component-wise) addition, these two add up to give (C, B) which is the vector from b to c, which has the length A.

![](img/a1b5599f48baeb859393ce93e4e978a5_48_1.png)

Figure 1.26: Right Triangle with vectors

This means that if we know the components of a vector, we know the lengths of the two legs of the right triangle formed by the triangle whose hypotenuse is the vector and whose legs are its X and Y components. For example, say we have a vector A, represented with components (4, 3), as shown:

![](img/a1b5599f48baeb859393ce93e4e978a5_49_0.png)

Figure 1.27: The (4, 3) Vector Decomposed into Components

We know that adding the vector from b to a with the vector from a to c gives us the vector from b to c with the length of A. Thanks to the Pythagorean Theorem, we can calculate the length of A as follows:

A = \sqrt{4^2 + 3^2} = \sqrt{16 + 9} = \sqrt{25} = 5

Since we can always break a vector down into its X and Y components, and because this vector can form a right triangle with these vectors, we can always use the Pythagorean Theorem to calculate its magnitude. In short, to get the length of a vector V use:

|V| = \sqrt{V_X^2 + V_Y^2}

Where |V| is the magnitude of the vector and V_X and V_Y are its X and Y components, respectively.

You have used component-wise addition and subtraction (which will hereafter be referred to as vector addition and vector subtraction, respectively) to aid us in our calculations, but it turns out that addition and subtraction also has geometric significance for vectors.

## Geometric Significance of Vector Addition and Subtraction

This also leads us to another important concept regarding vectors.

We know that the vectors B and C formed by the two legs of the right triangle above can be added together to obtain A. As it turns out, this is a specific example of a general rule regarding vector addition. Observe the vectors below:

![](img/a1b5599f48baeb859393ce93e4e978a5_50_0.png)

The triangle formed by the vectors E, F and G is not a right triangle, thus the Pythagorean Theorem does not apply here. However, if we know the X and Y components of both E and F, and we perform vector addition on E and F, we will obtain the vector G. That is, if we take any vector F, placed such that its tail is at the head of another vector E, then performing vector addition of E and F will result in the vector G which is the vector whose tail is at the tail of E and whose head is at the head of F. In short,

E + F = G

Also, note that negating a vector (multiplying each of its components by -1) results in a vector pointed in exactly the opposite direction.

![](img/a1b5599f48baeb859393ce93e4e978a5_51_0.png)

Figure 1.29: Negation of a Vector

And multiplying a vector by a scalar (a single value) will scale the vector by that number. Multiplying a vector by 0.5 will result in each of its components multiplied by 0.5 and the length of the vector itself will be half its original value. Feeling skeptical? Let's try this on the vector (4, 3), as we saw above, is 5. Multiplying this vector by 0.5 results in (2, 1.5). The magnitude of this vector is calculated as follows:

```
\sqrt{2^2 + 1.5^2} = 2.5
```

which is exactly half of the length of the original vector, 5.

Vector subtraction works the same way as vector addition. Namely, it is performed component-wise. It also has geometric significance, similarly to vector addition. Suppose we want to subtract the vector F from E in the below diagram:

![](img/a1b5599f48baeb859393ce93e4e978a5_52_0.png)

Figure 1.30: Adding Vectors E and F vs. Subtracting F from E

Subtracting F from E is equivalent to adding a negative F to E, so another way to look at E – F would be E + (-F).

Now that you understand the geometric significance of vector addition and subtraction, you can cleverly figure out directions and distances among objects in the world. This will come in handy quite often in the gameplay programming you will learn throughout this book.

## Summary

In this chapter, we learned that we needed an IDE such as Visual Studio (or Xcode for Mac users) and downloaded Unreal Engine, and now have the tools necessary to begin developing games! We have taken a look at the Epic Games Launcher and seen how it can be used as a valuable resource. We have also created a project and learned how to maneuver through the world and manipulate objects. We have explored coordinate systems and vectors and touched on some basic vector mathematics. This has given us the ability to create game projects, edit levels and transform objects, and be able to represent them mathematically in 3D space.

Now that we have the basics down, we are ready to dig deeper into the engine and start creating some code using Unreal Engine's powerful class hierarchy.

## Chapter 2 – Creating Actors with Blueprints

Unreal Engine is structured such that those using it to make games have an incredible amount of power and control. The engine is written in the C++ programming language, and as a result, has a hierarchical nature. In programming, using a hierarchical structure to organize code is known as object-oriented programming (OOP). We will learn what that means and how it pertains to the idea of classes and how Unreal Engine utilizes this methodology to structure the engine. We will distinguish between Is-A versus Has-A relationships and what that means. Then we will open our project and create some basic Blueprints and give them components, variables and functions. To understand these concepts, we must start by exploring the Unreal Engine class hierarchy.

In this chapter, we will cover the following topics:

- The Unreal Engine Class Hierarchy
- Is-A vs. Has-A Relationships
- Components
- Variables
- Functions

## Unveiling the Unreal Engine Class Hierarchy

Unreal Engine classes are organized according to a hierarchy. A class is a collection of properties such as variables (data) and functions (routines that run lines of code). A common analogy to classes in programming is one where we observe the animal kingdom. The class of creature called animal contains a set of characteristics all animals share. All animals must feed, for example. However there are more specific types of animal such as mammal or reptile. Since both mammal and reptile are animals, they both must feed. However mammals have fur, whereas reptiles have scales.

So while we can say that mammals and reptiles are both animals, we cannot say that all animals are mammals or all animals are reptiles. It is a one-way relationship. In other words, a mammal is an animal, but an animal is not a mammal (necessarily). The mammal class can be further sub-classed into more specific creatures. For example, there is the dog class and the cat class and this pattern can continue indefinitely. We have just described a hierarchy of classes (albeit without using proper biology terms, but hey, this isn't a biology book).

You can see this hierarchy in the diagram below:

![](img/a1b5599f48baeb859393ce93e4e978a5_55_0.png)

Figure 2.1: Inheritance Chain for Animals

The different classes in Unreal Engine are organized in the same way. At the top of the hierarchy is the Object class. There are classes even higher in the hierarchy than this, but this is as high as you need to concern yourself with for now. Below the Object class comes the Actor, then the Pawn, and from the Pawn comes the Character.

## The Object Class

The Object class can be thought of as the animal class in the above example. It is the base class from which many other Unreal Engine classes are derived. It has basic capabilities that all Unreal Engine classes need, such as the ability to be kept track of by Unreal Engine's reflection system. In programming, reflection is the ability of a program to observe itself and keep track of its own state. Unreal's reflection system allows for garbage collection (automatic deletion of objects that are no longer being used), the ability to see C++ variables in the Unreal Engine editor via Blueprints and the Details panel, and more.

Because the Object class is so basic, it doesn't even have the capability of being placed in a level. In order to place an object in the level of your game, it must be at least derived from the Actor class.

## The Actor Class

The Actor class is derived from the Object class. In the animal example, it can be thought of as the mammal. It inherits traits from the Object class, such as being garbage collected, but it also has its own capabilities. Perhaps most importantly, it can be placed in the level.

The Actor class is filled with functions and variables that game developers would otherwise need to create themselves. Things like being able to access an Actor's location in space, destroy the Actor, spawn a new instance of the Actor... these are all features that are necessary for all items in the world to have. For this reason, the Actor and all classes that inherit from the Actor class get this functionality for free. The Actor class is the most common class that you will be using as a game developer in Unreal Engine.

## The Pawn Class
