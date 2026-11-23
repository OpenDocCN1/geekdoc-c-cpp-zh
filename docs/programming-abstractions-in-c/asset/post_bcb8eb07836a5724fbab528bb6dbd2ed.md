
## FIGURE A-22 The simpio.h interface (page 1 of 1)

```
/* File: simpio.h
 *
 * This interface exports a set of functions that simplify input/output
 * operations in C++ and provide some error-checking on console input.
 *
 */
#ifndef __simpio.h
#define __simpio.h

#include <string>

/* Function: getInteger
 * Usage: int n = getInteger(prompt);
 *
 * Reads a complete line from cin and scans it as an integer. If the scan
 * succeeds, the integer value is returned. If the argument is not a legal
 * integer or if extraneous characters (other than whitespace) appear in
 * the string, the user is given a chance to reenter the value. If
 * supplied, the optional prompt string is printed before reading the
 * value.
 */
int getInteger(string prompt = "");

/* Function: getReal
 * Usage: double x = getReal(prompt);
 *
 * Reads a complete line from cin and scans it as a floating-point number.
 * If the scan succeeds, the floating-point value is returned. If the
 * input is not a legal number or if extraneous characters (other than
 * whitespace) appear in the string, the user is given a chance to reenter
 * the value. If supplied, the optional prompt string is printed before
 * reading the value.
 */
double getReal(string prompt = "");

/* Function: getLine
 * Usage: string line = getLine(prompt);
 *
 * Reads a line of text from cin and returns that line as a string. The
 * newline character that terminates the input is not stored as part of the
 * return value. If supplied, the optional prompt string is printed before
 * reading the value.
 */
std::string getLine(std::string prompt = "");
#endif
```

## FIGURE A-23 The sound.h interface (page 1 of 2)

```
/*
 * File:   sound.h
 *
 * This interface defines a class that represents a sound.
 */

#ifndef _sound_h
#define _sound_h

/*
 * Class: Sound
 *
 * This class encapsulates a sound file, which is typically specified in
 * the constructor.
 */

class Sound {
public:

/*
 * Constructor: Sound
 * Usage: Sound sound;
 *        Sound sound(filename);
 *
 * Creates a Sound object.  The default constructor creates an empty sound
 * that cannot be played.  The second form initializes the sound by reading
 * in the contents of the specified file.
 */

Sound();
Sound(std::string filename);

/*
 * Destructor: ~Sound
 * Usage: (usually implicit)
 *
 * Frees the memory associated with the sound.
 */

~Sound();

/*
 * Method: play
 * Usage: sound.play();
 *
 * Plays the sound synchronously and waits for the sound to finish before
 * returning.
 */

void play();

/* Method: start
 * Usage: sound.start();
 * Starts playing the sound asynchronously.
 */
void start();

/* Method: stop
 * Usage: sound.stop();
 * Stops playing the sound.
 */
void stop();

#include "private/soundpriv.h"
};
#endif
```

## FIGURE A-24 The stack.h interface (page 1 of 2)

```
/*
 * File: stack.h
 *
 * This interface exports the Stack class, which implements a collection
 * that processes values in a last-in/first-out (LIFO) order.
 */

#ifndef _stack_h
#define _stack_h

#include "error.h"
#include "vector.h"

/*
 * Class: Stack<ValueType>
 *
 * This class models a linear structure called a stack in which values are
 * added and removed only from one end.  This discipline gives rise to a
 * last-in/first-out behavior (LIFO) that is the defining feature of
 * stacks.  The fundamental stack operations are push (add to top) and pop
 * (remove from top).
 */

template <typename ValueType>
class Stack {

public:

/*
 * Constructor: Stack
 * Usage: Stack<ValueType> stack;
 * ------------------------------
 * Initializes a new empty stack.
 */

Stack();

/*
 * Destructor: ~Stack
 * Usage: (usually implicit)
 * --------------------------
 * Frees any heap storage associated with this stack.
 */

~Stack();

/*
 * Method: size
 * Usage: int n = stack.size();
 * -----------------------------
 * Returns the number of values in this stack.
 */

int size() const;

/* Method: isEmpty
 * Usage: if (stack.isEmpty()) . . .
 * Returns true if this stack contains no elements.
 */
bool isEmpty() const;

/* Method: clear
 * Usage: stack.clear();
 * Removes all elements from this stack.
 */
void clear();

/* Method: push
 * Usage: stack.push(value);
 * Pushes the specified value onto this stack.
 */
void push(ValueType value);

/* Method: pop
 * Usage: ValueType top = stack.pop();
 * Removes the top element from this stack and returns it. This method
 * signals an error if called on an empty stack.
 */
ValueType pop();

/* Method: peek
 * Usage: ValueType top = stack.peek();
 * Returns the value of top element from this stack, without removing it.
 * This method signals an error if called on an empty stack. For
 * compatibility with the STL classes, this method is also exported under
 * the name top, in which case it returns the value by reference.
 */
ValueType peek() const;
ValueType & top();

#include "private/stackpriv.h"
};
#include "private/stackimpl.cpp"
#endif
```

## FIGURE A-25 The strlib.h interface (page 1 of 3)

```
/*
 * File: strlib.h
 *
 * This interface exports several useful string functions that are not
 * included in the C++ string library.
 */
#ifndef _strlib_h
#define _strlib_h
#include <string>
/*
 * Function: integerToString
 * Usage: string s = integerToString(n);
 *
 * Converts an integer into the corresponding string of digits. For
 * example, calling integerToString(123) returns the string "123".
 */
std::string integerToString(int n);
/*
 * Function: stringToInteger
 * Usage: int n = stringToInteger(str);
 *
 * Converts a string of digits into an integer. If the string is not a
 * legal integer or contains extraneous characters other than whitespace,
 * stringToInteger calls error with an appropriate message.
 */
int stringToInteger(std::string str);
/*
 * Function: realToString
 * Usage: string s = realToString(d);
 *
 * Converts a floating-point number into the corresponding string form.
 * For example, calling realToString(23.45) returns the string "23.45".
 */
std::string realToString(double d);
/*
 * Function: stringToReal
 * Usage: double d = stringToReal(str);
 *
 * Converts a string representing a real number into its corresponding
 * value. If the string is not a legal floating-point number or contains
 * extraneous characters other than whitespace, stringToReal calls error
 * with an appropriate message.
 */
double stringToReal(std::string str);

/* Function: toUpperCase
 * Usage: string s = toUpperCase(str);
 * ------------------------------
 * Returns a new string in which all lowercase characters have been
 * converted into their uppercase equivalents.
 */
std::string toUpperCase(std::string str);


/* Function: toLowerCase
 * Usage: string s = toLowerCase(str);
 * ------------------------------
 * Returns a new string in which all uppercase characters have been
 * converted into their lowercase equivalents.
 */
std::string toLowerCase(std::string str);


/* Function: equalsIgnoreCase
 * Usage: if (equalsIgnoreCase(s1, s2)) . . .
 * ------------------------------
 * Returns true if s1 and s2 are equal discounting differences in case.
 */
bool equalsIgnoreCase(std::string s1, std::string s2);

/*
 * Function: startsWith
 *
 * Usage: if (startsWith(str, prefix)) . . .
 *
 * Returns true if the string str starts with the specified prefix, which
 * may be either a string or a character.
 */
bool startsWith(std::string str, std::string prefix);
bool startsWith(std::string str, char prefix);
/*
 * Function: endsWith
 *
 * Usage: if (endsWith(str, suffix)) . . .
 *
 * Returns true if the string str ends with the specified suffix, which may
 * be either a string or a character.
 */
bool endsWith(std::string str, std::string suffix);
bool endsWith(std::string str, char suffix);
/*
 * Function: trim
 *
 * Usage: string trimmed = trim(str);
 *
 * Returns a new string after removing any whitespace characters from the
 * beginning and end of the argument.
 */
std::string trim(std::string str);
#endif
