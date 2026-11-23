
Ideally, you would like to be able to find the smallest possible dominating set, but that is known to be a computationally difficult task—too expensive for most graphs. The following algorithm usually finds a relatively small dominating set, even though it does not always produce the optimal result:

- 1. Start with an empty set S.
- 2. Consider each graph node in order of decreasing degree. In other words, you want to start with the node that has the most neighbors and then work down through the nodes with fewer neighbors. If two or more nodes have the same degree, you can process them in any order.
- 3. If the node you chose in step 2 is not redundant, add it to S. A node is redundant if it and all of its neighbors are neighbors of some node already in S.
- 4. Continue until S dominates the entire graph.

Write a template function

```
template <NodeType, ArcType>
Set<NodeType> *
findDominatingSet(Graph<NodeType, ArcType> & g) ;
```

that uses this algorithm to find a small dominating set for the graph g.

- 15. Graph algorithms are often well suited to distributed implementations in which processing is performed at each node in the graph. In particular, such algorithms are used to find optimal transmission routes in a computer network. As an example, the following graph shows the first 10 nodes in the ARPANET—the network created by the Advanced Research Projects Agency (ARPA) of the U.S. Department of Defense—which was the forerunner of today’s much more sophisticated Internet:

![](img/0b1a45d6f24e03accf8c3b950de16661_850_0.png)

Each node in the early ARPANET consisted of a small computer called an Interface Message Processor, or IMP. As part of the network operation, each IMP sent messages to its neighbors indicating the number of hops from that node to every other node, to the extent that the IMP possessed that information. By monitoring the messages coming in, each IMP could quickly develop useful routing information about the network as a whole.

To make this idea more concrete, imagine that every IMP maintains an array in which each index position corresponds to one of the nodes. When things are up and running, the array in the Stanford IMP (STAN) should have the following contents:

| 4 | 3 | 3 | 4 | 3 | 2 | 1 | 0 | 1 | 2 |
|---|---|---|---|---|---|---|---|---|---|
| BBN | CMU | HARV | MIT | NRL | RAND | SRI | STAN | UCLA | UTAH |

The interesting question, however, is not so much what the array contains as it is how the network computes and maintains these counts. When a node is restarted, it has no knowledge of the complete network. In fact, the only information the Stanford node can determine on its own is that its own entry is 0 hops away. Thus, at start-up time, the array in the STAN node looks like this:

| ? | ? | ? | ? | ? | ? | ? | 0 | ? | ? |
|---|---|---|---|---|---|---|---|---|---|
| BBN | CMU | HARV | MIT | NRL | RAND | SRI | STAN | UCLA | UTAH |

The routing algorithm then proceeds by letting each node forward its routing array to its neighbors. The Stanford IMP, for example, sends its array off to SRI and UCLA. It also receives similar messages from its neighbors. If the IMP at UCLA has just started up as well, it might send a message containing the array

| ? | ? | ? | ? | ? | ? | ? | ? | 0 | ? |
|---|---|---|---|---|---|---|---|---|---|
| BBN | CMU | HARV | MIT | NRL | RAND | SRI | STAN | UCLA | UTAH |

This message provides the Stanford node with some interesting information. If its neighbor can get to UCLA in 0 hops, then the Stanford node can get there in 1. As a result, the Stanford node can update its own routing array as follows:

| ? | ? | ? | ? | ? | ? | ? | 0 | 1 | ? |
|---|---|---|---|---|---|---|---|---|---|
| BBN | CMU | HARV | MIT | NRL | RAND | SRI | STAN | UCLA | UTAH |

In general, whenever any node gets a routing array from its neighbor, all it has to do is go through each of the known entries in the incoming array and replace the corresponding entry in its own array with the incoming value plus one, unless its own entry is already smaller. In a very short time, the routing arrays throughout the entire network will have the correct information.

Write a program that uses the graph package to simulate the calculations of this routing algorithm on a network of nodes.

- 16. Use the algorithm from section 19.7 to implement the `PriorityQueue` class so that it uses a heap as its underlying representation.

## Appendix A Library Interfaces

| Interface | Page |
|-----------|------|
| cmpfn.h | 846 |
| console.h | 847 |
| direction.h | 848 |
| error.h | 850 |
| filelib.h | 851 |
| foreach.h | 857 |
| gevents.h | 858 |
| graph.h | 872 |
| graphics.h | 877 |
| grid.h | 885 |
| gtypes.h | 888 |
| gwindow.h | 893 |
| hashmap.h | 902 |
| hashset.h | 905 |
| lexicon.h | 911 |
| map.h | 914 |
| point.h | 917 |
| pqueue.h | 919 |
| queue.h | 922 |
| random.h | 925 |
| set.h | 926 |
| simpio.h | 931 |
| sound.h | 932 |
| stack.h | 934 |
| strlib.h | 936 |
| thread.h | 939 |
| tokenscanner.h | 943 |
| vector.h | 949 |

## FIGURE A-1 The cmpfn.h interface (page 1 of 1)

```
/* File: cmpfn.h
 *
 * This interface exports a template function for comparing values of an
 * unspecified type.  Most clients will have no need to use this interface
 * explicitly.  Its primary purpose is to provide a default comparison
 * function that allows maps and sets to use the standard operators defined
 * for their base type.
 */
#ifndef _cmpfn_h
#define _cmpfn_h
/*
 * Function: operatorCmp
 * Usage: int sign = operatorCmp(v1, v2);
 * ---------------------------------------
 * This template function is a generic function that compares two values
 * using the built-in == and < operators.  It is supplied as a convenience
 * for those situations where a comparison function is required, and the
 * type has a built-in ordering that you would like to use.
 */
template <typename Type>
int operatorCmp(Type v1, Type v2);
#include "private/cmpfnimpl.cpp"
#endif
```

## FIGURE A-2 The console.h interface (page 1 of 1)

```
/* File: console.h
 *
 * This header file redirects the cin, cout, and cerr channels to use a
 * console window. This file must be included in the source file that
 * contains the main method, although it may be included in other source
 * files as well.
 */
#ifndef _console_h
#define _console_h
#include <string>
/*
 * Function: setConsoleFont
 * Usage: setConsoleFont(font);
 *
 * Changes the font used for the console. The font parameter is typically
 * a string in the font family-style-size. In this string, family is the
 * name of the font family; style is either missing (indicating a plain
 * font) or one of the strings Bold, Italic, or BoldItalic; and size is an
 * integer indicating the point size. If any of these components is
 * specified as an asterisk, the existing value is maintained. The font
 * parameter can also be a series of such specifications separated by
 * semicolons, in which the first available font on the system is used.
 */
void setConsoleFont(const std::string & font);
/*
 * Function: setConsoleSize
 * Usage: setConsoleSize(width, height);
 *
 * Changes the size of the console to the specified dimensions, measured in
 * pixels.
 */
void setConsoleSize(double width, double height);
#include "private/main.h"
#endif
```

## FIGURE A-3 The direction.h interface (page 1 of 2)

```
/*
 * File: direction.h
 *
 * This interface exports an enumerated type called Direction whose
 * elements are the four compass points: NORTH, EAST, SOUTH, and WEST.
 */

#ifndef _direction_h
#define _direction_h

#include <iostream>
#include <string>
#include "foreach.h"

/*
 * Type: Direction
 *
 * This enumerated type is used to represent the four compass directions.
 */

enum Direction { NORTH, EAST, SOUTH, WEST };

/*
 * Function: leftFrom
 * Usage: Direction newdir = leftFrom(dir);
 * ------------------------------
 * Returns the direction that is to the left of the argument.
 */

Direction leftFrom(Direction dir);

/*
 * Function: rightFrom
 * Usage: Direction newdir = rightFrom(dir);
 * ------------------------------
 * Returns the direction that is to the right of the argument.
 */

Direction rightFrom(Direction dir);

/*
 * Function: opposite
 * Usage: Direction newdir = opposite(dir);
 * ------------------------------
 * Returns the direction that is opposite to the argument.
 */

Direction opposite(Direction dir);
```
