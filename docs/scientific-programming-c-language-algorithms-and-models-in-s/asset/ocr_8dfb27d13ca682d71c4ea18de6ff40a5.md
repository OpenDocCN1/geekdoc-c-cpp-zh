# Chapter 16

# Dynamic data structures

> > The universe (which others call the Library) is composed of an indefinite, perhaps infinite number of hexagonal galleries [...]
> > From any hexagon one can see the floors above and
> below—one after another, endlessly.
> >
> > Jorge Luis Borges, *The Library of Babel* (1941).

Nowadays, computers are more an more in charge of the storage and management of large amounts of data. Think, for instance, of the ongoing digitization of archives and libraries.

We should imagine a data set managed by a computer as a dynamic set, varying in time, on which we can operate. For example, we can insert, delete or search data. Of course there exists a large number of algorithms performing these operations. A complete treatment of this subject would take a lot of time. Instead, in this chapter we show some data structures which are more complex than those described in Chapter 5, but are still relatively simple. We start from the linear data structures and get to the binary tree. In Chapter 13 we already introduced linked lists and binary trees. Here, we treat them in a more complete way.

The aim of this chapter is twofold. First of all, we want to introduce some basic concepts on how to store and manage data on a computer. Second, we want to show how we can efficiently create these structures in C. Once more, we will discover how useful recursive functions can be. To represent basic, but concrete data, we mostly consider plain integer numbers. The extension to more complicated data is straightforward.