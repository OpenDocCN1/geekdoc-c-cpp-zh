
puddles of diesel (which is nasty stuff). That was when I finally became a good programmer. I'm still learning now. I learn new ways of doing things or new features of languages. No programmer ever stops learning. I have, in fact, learned Java (aided and abetted by my friends Graham and Nick) just so that I can write this book.

![](img/88ab59a8a914ad6d2054af193af2fe40_54_0.png)

- 3.1 You are about to start to learn to program. Have a quick look through the rest of this book and through your Local Guide. Plan how you are going to spend your time, and write down your plan. Are you going to read a chapter a week or one a day? How much time can you spend on practice? If you're following a lecture course, how are the lectures structured? What topics will you be covering, and when?

- 3.2 If you have the chance, talk to someone who can program. Find out how they learned and ask them what they remember as being especially difficult or easy. Why not ask your lecturer?

- 3.3 Take a look at the BlueJ Java environment; you can download it for free from http://www.bluej.org/. Have a play with some of the examples that come with the system, and decide whether you want to use it.

- 3.4 Have a closer look at some of the early BlueJ examples. Take a look at the Java code that lurks behind the diagrams. Is there anything there that you can understand? What have the authors put in the programs to help you?

Finally, take a look at the list of the things you're going to need. Make sure that you've got them all and that you know how to use your editor and compiler. I can't help you with this but hopefully your Local Guide can. I'm going to have to assume that you've done it!

![](img/88ab59a8a914ad6d2054af193af2fe40_55_0.png)

Learning to program is difficult but it is not impossible. You're going to have to do a fair bit of work; in particular, you're going to have to do a lot of practice.

A long time ago, when I was learning programming at university, the author of the book we used (a wise man called Doug Cooper) wrote in the preface that:

> Now, when I lecture I encourage any student who isn't so confident to make a smart friend, and to stick by her side for the term. After all, that's how I survived my own first programming class. When I write, I try to be that friend ...

I can't think of any better final advice to give you now than that. That book got me through my first programming course too and I still use it now, even if it is a bit battered. Let's hope this one does the same for you. If you can make a smart friend that's even better! If you can't find a smart friend find a friend who's about as smart as you.

Now that you understand what learning to program is all about and you've got all the stuff you need let's go and learn to program!

![](img/88ab59a8a914ad6d2054af193af2fe40_55_1.png)

## Chapter 4 Objects The Building Block

- Methods
- A + 5x □
- B - 2x □
- C - 1x □
- D - 2x □
- E - 7x △

![](img/88ab59a8a914ad6d2054af193af2fe40_56_0.png)

![](img/88ab59a8a914ad6d2054af193af2fe40_56_1.png)

![](img/88ab59a8a914ad6d2054af193af2fe40_56_2.png)

![](img/88ab59a8a914ad6d2054af193af2fe40_57_0.png)

You already know that Java is an object-oriented programming language. Many other currently popular programming languages including C++, Python, and C# also use this object-oriented approach. This means, not surprisingly, that programming in Java (and these other languages) is based around the use of objects; objects are the basic building block of any object-oriented computer program. Java takes the idea further than some other object-oriented languages to the extent that almost everything in a Java program is an object; even the Java program itself looks rather like an object (even if it isn't actually one).

One of the key advantages claimed for object-oriented programming is that the programs developed to implement an object required for use in one problem can be used again in another problem; the programs to implement the object are portable. This potential for code re-use is one of the reasons why object-oriented programming is currently so popular; code re-use has the potential to save a lot of time and therefore money.

This sort of re-use is one of the main ideas of an object. After reading this chapter you should understand that objects are the basic component of any object-oriented computer program and you should also understand what exactly object-oriented means. You should understand how an object is characterised by its attributes and its methods, and you should be able to suggest likely attributes and methods for objects that might be found in some everyday applications.

There is very little in this chapter that is specific to Java. The principles of objects, attributes, and methods are the same in any object-oriented language, and even in some database systems that use a similar, object-oriented approach. In fact, if you've done any work with databases you'll probably see some clear overlaps between what you've learned there and this chapter.

![](img/88ab59a8a914ad6d2054af193af2fe40_57_1.png)

Before starting to write object-oriented computer programs you obviously need to know what exactly an object is in this context. Informally an object is something of interest in a real-world problem. When a computer program is written to solve this problem an object becomes something that is processed or manipulated by the program. The object has values of interest that are processed to produce the required results, so it would probably be more accurate to say that the program manipulates or processes these values rather than the object itself. Objects are sometimes called “entities”, especially in the area of database design.1

Objects have values that describe them, called attributes. An attribute is simply some property that characterises an object; people have attributes such as name, height, shoe size, and so on. In object-oriented programming some objects can also have procedures (some might call them functions) that use the values associated with the object to calculate some other value or to achieve some effect; these are called methods. A method is some set of steps that can be carried out to do something useful or interesting with an object; obviously a method often makes use of values of an object’s attributes. An object is therefore defined by the values of its attributes and the behaviour of its methods.

More formally an object type corresponds to a homogeneous group of objects in the real world. Examples might be ducks, pop singers, or people called James. Each object type has a particular set of instances, for example, Elvis, 3 Britney Spears, and James Gosling. An object type has attributes and methods and each instance of the object type has particular values for these attributes and therefore different behaviours (or the methods) for each of these. Normally they are taken together as a unit for an object type and are usually described together.

An object type is sometimes called a class. This is the word that we will meet later on in Java, and is the name used in most object-oriented programming languages. This chapter is not about a specific language, so we’ll stick with the more general “object type”, but remember that these are basically the same thing.

Let's look at these ideas in more detail.

### Attributes

Objects are all around us. You’re holding one in your hand now.4 The object you are holding is a book. Imagine that you were trying to describe this book to someone else so that they could go and find it in a library full of similar books. You’d probably tell them the title, maybe the name of the author, and perhaps you’d also describe the cover. You would tell them some things that were special about this book; you would tell them the things that uniquely identify it among all other books. You would not tell them that the book is printed on paper because all books are like that. You would concentrate on the things that make this book easily identifiable among all other books. In object-oriented terms you would be telling them about the values of this book’s attributes.

An object’s attributes are the features that identify or characterise it. A book has a title, an author, an ISBN number, and many more attributes (look at the

- 1 You may have done some entity-relationship modelling. Objects and entities as used in this sense are much the same thing.
- 2 It means “all the same sort of thing”.
- 3 The duck, not the singer.
- 4 Or else you’re reading this in a very strange way.
