

## 图 A-26 thread.h 接口（第 1 页，共 4 页）

```cpp
/* File: thread.h
 * This interface exports a simple, platform-independent thread
 * abstraction, along with simple tools for concurrency control.
 */
#ifndef _thread_h
#define _thread_h

#include <string>

/* Forward definition */
class Lock;

/* Class: Thread
 * The Thread class encapsulates a lightweight process running in the same
 * address space as the creator.  The class itself is opaque and is
 * manipulated by top-level functions as illustrated in the following
 * paradigm:
 *
 *   Thread child = fork(fn);
 *   ... code for the parent thread . . .
 *   join(child);
 *
 * This code calls fn so that it runs in parallel with the parent code.
 */
class Thread {
public:
/* Constructor: Thread
 * Usage: Thread thread;
 * ------------------
 * Creates an inactive thread variable that will typically be overwritten
 * by the result of a fork call.
 */
Thread();

/* Destructor: ~Thread
 * Usage: (usually implicit)
 * --------------------------
 * Frees any dynamic storage associated with the thread.
 */
~Thread();
```

## 图 A-26 thread.h 接口（第 2 页，共 4 页）

```cpp
/* Method: toString
 * Usage: string str = thread.toString();
 * ------------------------------
 * Converts the thread to a string.
 */
std::string toString();

#include "private/threadpriv.h"
};

/* Function: fork
 * Usage: Thread child = fork(fn);
 *        Thread child = fork(fn, data);
 * ------------------------------
 * Creates a child thread that calls fn in an address space shared with the
 * current thread.  The second form makes it possible to pass an argument
 * to fn, which may be of any type.
 */
Thread fork(void (*fn)());

template <typename ClientType>
Thread fork(void (*fn)(ClientType & data), ClientType & data);

/* Function: join
 * Usage: join(thread);
 * ------------------------------
 * Waits for the specified thread to finish before proceeding.
 */
void join(Thread & thread);

/* Function: yield
 * Usage: yield();
 * ------------------------------
 * Yields the processor to allow another thread to run.
 */
void yield();

/* Function: getCurrentThread
 * Usage: Thread self = getCurrentThread();
 * ------------------------------
 * Returns the currently executing thread.
 */
Thread getCurrentThread();
```

## 图 A-26 thread.h 接口（第 3 页，共 4 页）

```cpp
/*
 * Class: Lock
 *
 * This class represents a simple lock used to control concurrency.  The
 * usual strategy for using locks is to use the synchronized macro
 * described later in this interface.
 */

class Lock {
public:
/*
 * Constructor: Lock
 * Usage: Lock lock;
 * -----------------
 *
 * Initializes a lock, which is initially in the unlocked state.
 */

Lock();

/*
 * Destructor: ~Lock
 * Usage: (usually implicit)
 * -------------------------
 *
 * Frees any heap storage associated with the lock.
 */

~Lock();

/*
 * Method: wait
 * Usage: lock.wait();
 * ------------------
 *
 * Waits for some other thread to call signal on this lock.  This call
 * requires that the lock be held by the calling thread.  The effect of the
 * wait method is to release the lock and then wait until the desired
 * signal operation occurs, at which point the lock is reacquired and
 * control returns from the wait call.  The wait method is typically used
 * inside a critical section containing a while loop to check for a
 * specific condition.  The standard paradigm for using the waitThread
 * function looks like this:
 *
 * synchronized (lock) {
 *     while (conditional test) {
 *         lock.wait();
 *     }
 *     ... code to manipulate the locked resource . . .
 * }
 */

void wait();
```

## 图 A-26 thread.h 接口（第 4 页，共 4 页）

```cpp
/* Method: signal
 * Usage: lock.signal();
 *
 * Signals all threads waiting on the lock so that they wake up and recheck
 * the corresponding condition.
 */
void signal();

#include "private/lockpriv.h"

};

/*
 * Statement: synchronized
 * Usage: synchronized (lock) . . .
 *
 * Defines a critical section protected by the specified lock.  The general
 * strategy for using this facility is shown in the following paradigmatic
 * pattern:
 *
 * synchronized (lock) {
 *     . . . statements in the critical section . . .
 * }
 */

#include "private/synchronized.h"
#include "private/threadimpl.cpp"

#endif
```

## 图 A-27 tokenscanner.h 接口（第 1 页，共 6 页）

```cpp
/*
 * File: tokenscanner.h
 * --------------------
 * This file exports a TokenScanner class that divides a string into
 * individual logical units called tokens.
 */

#ifndef _scanner_h
#define _scanner_h

#include <iostream>
#include <string>
#include "lexicon.h"
#include "stack.h"

/*
 * Type: TokenType
 * ---------------
 * This enumerated type defines the values of the getTokenType method.
 */

enum TokenType { SEPARATOR, WORD, NUMBER, STRING, OPERATOR };

/*
 * Class: TokenScanner
 * -------------------
 * This class divides a string into individual tokens.  The typical use of
 * the TokenScanner class is illustrated by the following pattern, which
 * reads the tokens in the string variable input:

 *   TokenScanner scanner;
 *   scanner.setInput(input);
 *   while (scanner.hasMoreTokens()) {
 *     string token = scanner.nextToken();
 *     . . . process token . . .
 *   }

 * The TokenScanner class exports several additional methods that give
 * clients more control over its behavior.  Those methods are described
 * individually in the documentation.
 */

class TokenScanner {
public:
```

## 图 A-27 tokenscanner.h 接口（第 2 页，共 6 页）

```cpp
/* Constructor: TokenScanner
 * Usage: TokenScanner scanner;
 *        TokenScanner scanner(str);
 *        TokenScanner scanner(infile);
 * ------------------------------
 * Initializes a scanner object. The initial token stream comes from the
 * specified string or input stream, if supplied. The default constructor
 * creates a scanner with an empty token stream.
 */

TokenScanner();
TokenScanner(std::string str);
TokenScanner(std::istream & infile);

/* Destructor: ~TokenScanner
 * Usage: (usually implicit)
 * ------------------------------
 * Deallocates the storage associated with this scanner.
 */

~TokenScanner();

/* Method: setInput
 * Usage: scanner.setInput(str);
 *        scanner.setInput(infile);
 * ------------------------------
 * Sets the token stream for this scanner to the specified string or input
 * stream. Any previous token stream is discarded.
 */

void setInput(std::string str);
void setInput(std::istream & infile);

/* Method: hasMoreTokens
 * Usage: if (scanner.hasMoreTokens()) . . .
 * ------------------------------
 * Returns true if there are additional tokens for this scanner to read.
 */

bool hasMoreTokens();

/* Method: nextToken
 * Usage: token = scanner.nextToken();
 * ------------------------------
 * Returns the next token from this scanner. If nextToken is called when
 * no tokens are available, it returns the empty string.
 */

std::string nextToken();
```

## 图 A-27 tokenscanner.h 接口（第 3 页，共 6 页）

```cpp
/* Method: saveToken
 * Usage: scanner.saveToken(token);
 *
 * Pushes the specified token back into this scanner's input stream. On
 * the next call to nextToken, the scanner will return the saved token
 * without reading any additional characters from the token stream.
 */
void saveToken(string token);


/* Method: ignoreWhitespace()
 * Usage: scanner.ignoreWhitespace();
 *
 * Tells the scanner to ignore whitespace characters. By default, the
 * nextToken method treats whitespace characters (typically spaces and
 * tabs) just like any other punctuation mark and returns them as
 * single-character tokens. Calling
 *
 * scanner.ignoreWhitespace();
 *
 * changes this behavior so that the scanner ignore whitespace characters.
 */
void ignoreWhitespace();


/* Method: ignoreComments
 * Usage: scanner.ignoreComments();
 *
 * Tells the scanner to ignore comments. The scanner package recognizes
 * both the slash-star and slash-slash comment format from the C-based
 * family of languages. Calling
 *
 * scanner.ignoreComments();
 *
 * sets the parser to ignore comments.
 */
void ignoreComments();
```

