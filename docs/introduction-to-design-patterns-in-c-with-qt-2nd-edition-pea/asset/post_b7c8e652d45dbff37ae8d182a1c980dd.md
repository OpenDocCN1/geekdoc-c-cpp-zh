
Following are some hints:

- The CardDeck constructor generates a complete deck of cards in a convenient order.
- CardDeck::deal(int k) should use the random() function from <cstdlib> to pick k Card objects from the deck (removing each one from the deck after it is picked) to fill a CardHand object.
- Initialize the random() function from the system clock so that the results will be different each time you run the application. The syntax is `srand(time(0));`
- Evaluate the hand, using the rules of the game of bridge: Ace = 4, King = 3, Queen = 2, Jack = 1; all other cards have zero value. You can use this formula to calculate the return values for the getValue() functions.
- Example 6.29 is a piece of client code that you can start with, for testing your classes.

### EXAMPLE 6.29 src/cardgame/datastructure/cardgame-client.cpp

```
[ . . . ]
#include "carddeck.h"
#include <QTextStream>
#include <QtGui>
int main(int argc, char* argv[]) {
    QApplication app(argc, argv);
    QTextStream cout(stdout);
    CardDeck deck;
    CardHand hand;
    int handSize, playerScore, progScore;
    cout << "How many cards in a hand? " << flush;
    handSize = QInputDialog::getInt(0, QString("getInt()"),
    QString("How many cards in a hand?"), 1, 5);
    QMessageBox::StandardButton sb;
    do {
    hand = deck.deal(handSize);
    cout << "Here is your hand: " << endl;
    cout << hand.toString() << endl;
    playerScore = hand.getValue();
    cout << QString("Your score is: %1 points.")
    .arg(playerScore) << endl;

// Now a hand for the dealer:
hand = deck.deal(handSize);
progScore = hand.getValue();
cout << "Here is my hand." << endl;
cout << hand.toString() << endl;
cout << QString("My score is: %1 points.")
.arg(progScore) << endl;
cout << QString("%1 win!!")
.arg(playerScore > progScore ? "You" : "") << endl;
sb = QMessageBox::question(0, QString("QMessageBox::question()"),
QString("Another hand?"), QMessageBox::Yes | QMessageBox::No);
} while (sb == QMessageBox::Yes);
}
```

## 6.10 Containers of Pointers

In Section 1.15.1, you saw that all pointers are the same (small) size. That is just one of the reasons that you should prefer to work with containers of pointers rather than containers of objects. In the remaining parts of this book, many of the classes that you will use are members of inheritance trees—especially the classes used for GUI programming. As you saw in several examples in this chapter, a base class pointer can hold the address of a derived object. So, a container of base class pointers can hold addresses of any derived objects. Polymorphism then enables the appropriate functions to be called through these pointers at runtime. To use polymorphism there must be a prototype in the base class for each function that you may want to call—even if it cannot be defined in the base class. That is why pure virtual functions are sometimes needed. The base class provides the interface that can work with the concrete, derived objects.

Containers of pointers require careful destruction procedures to avoid memory leaks. Also, access to and maintenance of the pointers must be carefully controlled so that no attempt to dereference a null or undefined pointer is ever made. This is not as difficult as it might sound.

- When you add a pointer to the container, make sure that it is initialized immediately. If that is not possible, it should be assigned a value of 0.
- When an individual pointer is no longer needed, remove it and delete it. If immediate removal is not convenient for some reason, the deleted pointer should be reassigned or set to 0.
- When it is time to destroy a Qt container of pointers, call `qDeleteAll()`.
- `qDeleteAll()` is a generic algorithm that works with all Qt container classes.
- Each specific Qt container class has its own `clear()` member function.

## Copies, Copies, Copies

Using pointers gives rise to another important issue, which is magnified when working with containers of pointers. Always keep in mind that bad things can happen if you allow an object that contains pointers to be copied. One almost guaranteed recipe for disaster is letting the compiler supply the copy constructor and the copy assignment operator, both of which simply duplicate the host object’s pointers. With that approach, if a container of pointers (or an object with a pointer member) were passed as an argument for a value parameter in a function call, the function would make a local copy of that object that would be destroyed when it returned. Assuming that the destructor properly deleted the pointers, the original object would then contain one or more pointers to deleted memory, leading to the kind of memory corruption that is notoriously difficult to trace.

One way to avoid that problem is to make sure that the copy constructor and the copy assignment operator each make a deep copy of the host object; i.e., pointers in the new copy address new memory that contains exact copies of the data addressed by the host object’s pointers. Unfortunately, this approach can be prohibitively expensive in terms of system resources and is generally avoided. Section 11.5 discusses a more efficient approach that uses *resource sharing*.

The `QObject` class mentioned earlier, which can possess a container of pointers, deals with this issue by having a private copy constructor and a private copy assignment operator so that any attempt to make a copy would result in a compile error.

In Chapter 8 and subsequent chapters, there are several opportunities to work with containers of various types of pointers. There you will work with containers of `QObject` pointers that can hold the addresses of an enormous variety of objects, including all the “widgets” that you will use for graphical user interfaces (GUIs). In Chapter 9, “Widgets and Designer,” when you write GUI programs using many different kinds of widgets and layouts, all of which are QObjects, containers of base class pointers play a crucial role.

## Extended Example: A Simple Library

For the purposes of this example, we regard a library as a collection of various kinds of reference materials. First, we define classes to implement a simplified library as suggested by the abbreviated UML model Figure 6.8.

![](img/12fdd2321a174fc4308428425c32fe0d_242_0.png)

### FIGURE 6.8 Reference Library UML Diagram

The base class definition is shown in Example 6.30. Because all its constructors are protected, no RefItem object can be constructed by client code. Thus, RefItem is an abstract base class.

### EXAMPLE 6.30 src/pointer-container/library.h

```
[ . . . ]

class RefItem {
public:
	virtual ~RefItem();
	QString getItemType() const;
	QString getISBN() const;
QString getTitle() const;
int getNumberOfCopies() const;
virtual QString toString(QString sep="::") const;
void setNumberOfCopies(int newVal);
protected:
RefItem(QString type, QString isbn, QString title, int numCopies=1);
RefItem(QStringList& proplist);
private:
QString m_Type, m_ISBN, m_Title;
int m_NumberOfCopies;
};
```

Example 6.31 shows a few derived class definitions. The base class and each of the derived classes has a constructor that takes a single QStringList reference parameter. This greatly simplifies and facilitates the creation of objects when reading data from a file or taking information from the user. RefCategory, an enum type defined publicly within ReferenceBook, is intended to enumerate categories such as Literature, Music, Math, Science, Art, Architecture, etc. There are no input/output (I/O) operations in any of these classes. For this example, all I/O is handled by client code, leaving improvements as exercises for you.

### EXAMPLE 6.31 src/pointer-container/library.h

```
[ ... . . . ]

class Book : public RefItem {
public:
Book(QString type, QString isbn, QString title, QString author,
QString pub, int year, int numCopies=1);
Book(QStringList& proplist);
virtual QString toString(QString sep="::") const;
QString getAuthor() const;
QString getPublisher() const;
int getCopyrightYear() const;
private:
QString m_Author, m_Publisher;
int m_CopyrightYear;
};

class ReferenceBook : public Book {
public:
enum RefCategory {NONE = -1, Art, Architecture, ComputerScience, Literature,
Math, Music, Science};
```
