
![](img/bd41361c8cd4e736eeb035c1237fbe0f_836_0.png)

John von Neumann was a brilliant mathematician, physicist, logician, and computer scientist. His astonishing memory and the phenomenal speed at which he solved problems are legendary. Von Neumann used his talents not only for furthering his mathematical theories, but also for memorizing entire books and reciting them years after he had read them.

John von Neumann was born in Hungary in 1903, the oldest son of a wealthy Jewish banker. He was able to divide eight-digit numbers in his head by the age of 6. He entered high school by the time he was 11, and it wasn't long before his math teachers recommended that he be tutored by university professors. In spite of his interest in mathematics, von Neumann enrolled at the University of Berlin in 1921 to study chemistry. This decision was a compromise with his father, who wanted him to have a career that would allow him to make money. Five years later, he received his diploma in chemical engineering from the Technische Hochschule in Zürich. In the same year, however, von Neumann also received his doctorate in mathematics from the University of Budapest, with a thesis on set theory! During the period from 1926 to 1929, von Neumann lectured in Berlin and Hamburg while holding a Rockefeller fellowship for postdoctoral studies at the University of Göttingen.

Von Neumann came to the United States in the early 1930s to teach at Princeton, while still keeping his academic posts in Germany. He resigned the German posts when the Nazis came to power. While at Princeton, he worked with the talented British student Alan Turing, who would later become an important figure in computing theory. During World War II, von Neumann was hired as a consultant for the U.S. Armed Forces. Because of his knowledge of hydrodynamics, he was also called upon to participate in the construction of the atomic bomb in 1943.

Even though bombs and their performance fascinated von Neumann for many years, a fortuitous meeting in 1944 with Herbert Goldstine, a developer of one of the first electronic digital computers, introduced the mathematician to this new field. Von Neumann's chance conversation with Goldstine in a train station sparked a new fascination for him. He started working on the stored program concept and concluded that internally storing a program eliminated the hours of tedious labor required to reprogram computers (in those days). He also developed a new computer architecture to perform this storage task. In fact, today's computers are often referred to as von Neumann machines because the principles he described have proven so successful. Changes in computers over the past 40 years have been primarily in terms of the speed and composition of the circuits; the basic concepts developed by von Neumann have remained largely intact.

During the 1950s, von Neumann was a consultant for IBM, where he reviewed advanced technology projects. One such project was John Backus's FORTRAN, one of the first high-level programming languages. Von Neumann reportedly questioned why its development was necessary, asking why anyone would want more than one machine language. Von Neumann died in Washington, D.C., at the age of 54. We can only imagine the contributions that his brilliant mind might have made to computer science, had he lived longer.

## QUICK CHECK

![](img/bd41361c8cd4e736eeb035c1237fbe0f_837_0.png)

- 12.4.1 What is an object? (p. 620)
- 12.4.2 What is message passing? (p. 620)

## 12.5 Class Design Principles

Because classes are a fundamental building block of object-oriented programming, we now consider the principles that result in a well-designed class that can be used in the context of larger problems.

### Encapsulation

A primary principle for class design is encapsulation. The dictionary tells us that a capsule is a sealed container that protects its contents from outside contaminants or harsh conditions to keep them intact. To encapsulate something is to place it into a capsule. In object-oriented programming, the capsule is a class, and its attributes are the contents we want to protect. By itself, the class construct doesn't protect its attributes. Instead, we must consciously provide that protection by defining a formal interface that limits access from other classes.

**Encapsulation** Designing a class so that its attributes are isolated from the actions of external code except through the formal interface.

**Formal interface** The components of a class that are externally accessible, which consist of the class's nonprivate attributes and responsibilities.

What is a formal interface? In terms of class design, it is a written description of all the ways that the class may interact with other classes. The collection of responsibilities and nonprivate attributes defines the formal interface. In C++, we implement responsibilities with functions, and attributes are data fields within a class.

If the contents of an object can be changed only through a well-designed interface, then we don’t have to worry about bugs in the rest of the application affecting it in unintended ways. As long as we design the class so that its objects can handle any data that are consistent with the interface, we know that it is a reliable unit of software.

**Reliable** The property of a unit of software that it can be counted on to always operate consistently, according to the specification of its interface.

Here’s an analogy that illustrates the difference between a class that is encapsulated and one that is not. Suppose you are a builder, building a house in a new development. Other builders are working in the same development. If each builder keeps all of his or her equipment and materials within the property lines of the house that he or she is building, and enters and leaves the site only via its driveway, then construction proceeds smoothly. The property lines encapsulate the individual construction sites, and the driveway is the only interface by which people, equipment, and materials can enter or leave a site.

Now imagine the chaos that would occur if builders started putting their materials and equipment in other sites without telling one another. And what would happen if they began driving through other sites with heavy equipment to get to their own? The materials would get used in the wrong houses, tools would be lost or run over by stray vehicles, and the whole process would break down. FIGURE 12.8 illustrates this situation.

Let’s make this analogy concrete in C++ by looking at two interface designs for the same Date class—one encapsulated, and the other not encapsulated.

![](img/bd41361c8cd4e736eeb035c1237fbe0f_839_0.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_839_1.png)

FIGURE 12.8 Encapsulation Draws Clear Boundaries Around Classes; Failing to Encapsulate Classes Can Lead to Chaos

```
// Encapsulated interface --
// avoids errors due to misuse
private:
int month;
int day;
int year;

public:
void setDate
(int newMonth, int newDay,
int newYear);
// Checks that the new date is
// valid; otherwise, leaves the
// value unchanged
```

```
// Unencapsulated interface --
// potential source of bugs
public:
int month;
int day;
int year;
```

The interface on the right allows client code to directly change the fields of a Date object. Thus, if the client code assigns the values 14, 206, and 83629 to these fields, you end up with a nonsense date of the 206th day of the 14th month of the year 83629. The encapsulated implementation on the left makes these fields private. It then provides a public method that takes date values as arguments, and checks that the date is valid before changing the fields within the object.

This example shows that there is no special C++ syntax for encapsulation. Rather, we achieve encapsulation by carefully designing the class interface to ensure that its objects have complete control over what information enters and leaves them.
