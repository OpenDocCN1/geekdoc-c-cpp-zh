However, there are more differences at play than the superficial appearance of the code. In many cases, recursion functions often operate faster in the computer's memory than iterative functions. With increased complexity, the iterative function will slowdown more. Without going too far into how a computer's memory is managed, it's good to know that by using a recursive function you might be speeding things up, even if just by a tiny bit.

# 8.5.4 What We've Learned

As you might have guessed, there's a lot of information on recursion out on the vast sea of the internet. It's one of those topics that people tend to write about to prove their competence. Aside from the somewhat confusing nature of a function calling itself, the more important part of the recursion function is when the function *doesn't* call itself.

The programmers writing Unity must know that recursion is a tricky topic. Many functions provided like `GetComponentsInChildren()` do some recursion to iterate through all of the components in the gameObject's hierarchy. These functions supplant the necessity of writing your own function to do the same thing. That being said, at least now you know how the inner workings of the `GetComponent()` functions work.

# 8.6 LINQ

LINQ (language-integrated query) sorts objects and data.

Let's think for a moment about a data driven game in Unity 3D. A game where statistics, like hit points, magic, abilities, skills and the like are tracked and updated. You'll likely store a mass of data in either a spreadsheet, XML, Json file or database. This generates a long list of items with respective stats.

How then will we need to find and organize the items? One simple method is using LINQ, pronounced “link.” LINQ stands for *language-integrated query*, something Microsoft introduced to C# and the .NET Framework several years ago. LINQ draws techniques created for database engine queries like SQL. A database is a collection of information grouped and organized for searching and retrieval.

# 8.6.1 Lambdas and Arrays

Wading through a vast database of information can be intimidating. Writing a loop to search through an array and acting on each bit of data could be a verbose long-winded task. LINQ to the rescue. Instead of what might have been a rather tedious manual task of sifting through a scene with a bunch of monsters looking for the ones with the most hit points, you can now use the Linq library to sift through that data for you.

# 8.6.1.1 A Basic Example

We'll start with a simple way to find even numbers in an array of ints. This is found in the Chapter 8 Unity Project in the Ling_Scene in the Linq script on the game object of the same name.