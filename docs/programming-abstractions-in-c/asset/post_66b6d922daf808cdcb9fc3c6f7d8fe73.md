
## FIGURE A-3 The direction.h interface (page 2 of 2)

```cpp
/* Function: directionToString
 * Usage: string str = directionToString(dir);
 * --------------------------------------------------------------------------
 * Returns the name of the direction as a string.
 */

std::string directionToString(Direction dir);

/*
 * Operator: <<
 * Usage: cout << dir;
 * --------------------------------------------------------------------------
 * Overloads the << operator so that it is able to display Direction
 * values.
 */

std::ostream & operator<<(std::ostream & os, const Direction & dir);

/*
 * Operator: ++
 * Usage: dir++
 * --------------------------------------------------------------------------
 * Overloads the suffix version of the ++ operator to work with Direction
 * values. The sole purpose of this definition is to support the idiom
 *
 *    for (Direction dir = NORTH; dir <= WEST; dir++) . . .
 */

Direction operator++(Direction & dir, int);

#endif
```

## FIGURE A-4 The error.h interface (page 1 of 1)

```cpp
/*
 * File: error.h
 *
 * This file defines the ErrorException class and the error function.
 */

#ifndef _error_h
#define _error_h

#include <string>
#include <exception>

/*
 * Class: ErrorException
 *
 * This exception is thrown by calls to the error function, which makes it
 * possible for clients to respond to error conditions. Typical code for
 * catching errors looks like this:
 *
 * try {
 *   . . . code in which an error might occur . . .
 * } catch (ErrorException & ex) {
 *   . . . code to handle error condition . . .
 * }
 *
 * If an ErrorException is thrown at any point in the range of the try
 * (including in functions called from that code), control will jump
 * immediately to the error handler.
 */

class ErrorException : public std::exception {
public:
   ErrorException(std::string msg);
   virtual ~ErrorException() throw ();
   virtual std::string getMessage();

private:
   std::string msg;
};

/*
 * Function: error
 *
 * Usage: error(msg);
 *
 * Signals an error condition in a program by throwing an ErrorException
 * with the specified message.
 */

void error(std::string str);

#include "private/main.h"

#endif
```

## FIGURE A-5 The filelib.h Interface (page 1 of 6)

```cpp
/* File: filelib.h
 *
 * This file exports a standardized set of tools for working with files.
 * The library offers at least some portability across the file systems
 * used in the three supported platforms: Mac OSX, Windows, and Linux.
 * Directory and search paths are allowed to contain separators in any of
 * the supported styles, which usually makes it possible to use the same
 * code on different platforms.
 */

#ifndef _filelib_h
#define _filelib_h

#include <iostream>
#include <fstream>
#include <string>
#include "vector.h"

/* Function: openFile
 * Usage: if (openFile(stream, filename)) ...
 *
 * Opens the filestream stream using the specified filename.  This function
 * is similar to the open method of the stream classes, but uses a C++
 * string object instead of the older C-style string.  If the operation
 * succeeds, openFile returns true; if it fails, openFile sets the failure
 * flag in the stream and returns false.
 */
bool openFile(std::ifstream & stream, std::string filename);
bool openFile(std::ofstream & stream, std::string filename);

/* Function: promptUserForFile
 * Usage: string filename = promptUserForFile(stream, prompt);
 *
 * Asks the user for the name of a file.  The file is opened using the
 * reference parameter stream, and the function returns the name of the
 * file.  If the requested file cannot be opened, the user is given
 * additional chances to enter a valid file.  The optional prompt argument
 * provides an input prompt for the user.
 */
std::string promptUserForFile(std::ifstream & stream,
                              std::string prompt = "");
std::string promptUserForFile(std::ofstream & stream,
                              std::string prompt = "");
```

## FIGURE A-5 The filelib.h Interface (page 2 of 6)

```cpp
/* Function: readEntireFile
 * Usage: readEntireFile(is, lines);
 * ---------------------------------
 * Reads the entire contents of the specified input stream into the string
 * vector lines. The client is responsible for opening and closing the
 * stream. The vector can be either an STL vector or a Vector as defined
 * in the Stanford C++ libraries.
 * ---------------------------------
void readEntireFile(std::istream & is, Vector<std::string> & lines);
void readEntireFile(std::istream & is, std::vector<std::string> & lines);

/* Function: getRoot
 * Usage: string root = getRoot(filename);
 * ---------------------------------------
 * Returns the root of filename. The root consists of everything in
 * filename up to the last dot and the subsequent extension. If no dot
 * appears in the final component of the filename, getRoot returns the
 * entire name.
 * ---------------------------------------
std::string getRoot(std::string filename);

/* Function: getExtension
 * Usage: ext = getExtension(filename);
 * ------------------------------------
 * Returns the extension of filename. The extension consists of the
 * separating dot and all subsequent characters. If no dot exists in the
 * final component, getExtension returns the empty string. These semantics
 * ensure that concatenating the root and the extension always returns the
 * original filename.
 * ------------------------------------
std::string getExtension(std::string filename);

/* Function: getHead
 * Usage: head = getHead(filename);
 * --------------------------------
 * Returns all but the last component of a path name. The components of
 * the path name can be separated by any of the directory path separators
 * (forward or reverse slashes). The special cases are illustrated by the
 * following examples:
 *
 *   getHead("a/b") = "a"          getTail("a/b") = "b"
 *   getHead("a")   = ""           getTail("a")   = "a"
 *   getHead("a/")  = "/"          getTail("a/")  = "a"
 *   getHead("")    = "/"          getTail("")    = ""
 * ------------------------------------
std::string getHead(std::string filename);
```

## FIGURE A-5 The filelib.h Interface (page 3 of 6)

```cpp
/* Function: getTail
 * Usage: tail = getTail(filename);
 * -------------------------------
 * Returns the last component of a path name.  The components of the path
 * name can be separated by any of the directory path separators (forward
 * or reverse slashes).  For details on the interpretation of special
 * cases, see the comments for the getHead function.
 */
std::string getTail(std::string filename);
/* Function: defaultExtension
 * Usage: string newname = defaultExtension(filename, ext);
 * --------------------------------------------------------
 * Adds an extension to a file name if none already exists.  If the
 * extension argument begins with a leading *, any existing extension in
 * filename is replaced by ext.
 */
std::string defaultExtension(std::string filename, std::string ext);
/* Function: openOnPath
 * Usage: string pathname = openOnPath(stream, path, filename);
 * ----------------------------------------------------------
 * Opens a file using a search path.  If openOnPath is successful, it
 * returns the first path name on the search path for which stream open
 * succeeds.  The path argument consists of a list of directories that are
 * prepended to the filename, unless filename begins with an absolute
 * directory marker, such as / or -.  The directories in the search path
 * may be separated either by colons (Unix or Mac OS) or semicolons
 * (Windows).  If the file cannot be opened, the failure bit is set in the
 * stream parameter, and the openOnPath function returns the empty string.
 */
std::string openOnPath(std::ifstream & stream, std::string path,
                       std::string filename);
std::string openOnPath(std::ofstream & stream, std::string path,
                       std::string filename);
/* Function: findOnPath
 * Usage: string pathname = findOnPath(path, filename);
 * --------------------------------------------------
 * Returns the canonical name of a file found using a search path.  The
 * findOnPath function is similar to openOnPath, except that it doesn't
 * actually return an open stream.  If no matching file is found,
 * findOnPath returns the empty string.
 */
std::string findOnPath(std::string path, std::string filename);
```
