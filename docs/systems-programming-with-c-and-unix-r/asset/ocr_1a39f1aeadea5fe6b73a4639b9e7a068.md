struct definition, and others can be accessed via system calls. For example, a program does not generally need to know the memory location of the temporary buffer storage or its size. It is, however, sometimes important to control the type of buffering on the stream. The setvbuf() function can be used to change the type of buffering on an existing stream.

The topic of buffering is revisited in Section 8.4.1 in the context of graphics and interfaces, along with the related topics of echoing and blocking. Controlling buffering is often more important for graphical interfaces than for text streams.

# 5.3 • Pipes

The term pipe is used in several contexts in I/O. Sometimes, the word “pipe” is used interchangeably with “stream” to refer to a flow of bytes between a source and destination. More often, it is used in contexts where streams are reconnected to alternate sources or destinations. An analogy to plumbing can be made as follows: imagine a water pipe that is disconnected at its source but left connected at its other end. The disconnected end is then reconnected to an alternate source. By modeling a stream on this concept, one can think of the connections at stream ends as pipe fittings. The process of connecting and reconnecting streams is referred to as piping, or pipelining. The analogy also extends to replacing a single pipe-to-pipe fitting with a three-way fitting, connecting one source to two destinations. One can imagine reconnecting the standard out stream so that it simultaneously sends the same bytes to a file and a display. This is another example of piping.

Section 5.1 discussed how streams can be created and terminated using file I/O functions. There is another set of functions, including pipe() and dup(), that can be used to manipulate stream connections. These functions are system calls and are discussed in more detail in Chapter 7. In this section, we focus on manipulating stream connections at the shell level.

Recall that the O/S automatically creates three streams for every running program. Most shells provide the ability to redirect those streams at startup. Table 5.1 lists the three most common options. In order to demonstrate their functionality, we will make use of the following code:

```
#include <stdio.h>
main()
{
int x,s;
s=0;
```