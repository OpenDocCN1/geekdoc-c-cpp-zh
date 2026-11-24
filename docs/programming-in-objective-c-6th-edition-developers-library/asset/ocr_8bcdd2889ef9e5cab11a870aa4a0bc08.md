# Note

This might be the most instructive exercise in the entire text, but it's not easy! Figure 15.6 shows what a sample MusicCollection called myMusic might look like. It has three playlists, which include the main playlist library. The library contains five songs. playlist1 has two songs, and playlist2 has one. Here are some hints: Make good use of the NSMutableArray class and just store references (and not copies) of your songs in each new playlist. (Use the addObject: method to do that.)

![](bbox=[0.2, 0.2, 0.8, 0.58])

# Figure 15.6 Example music collection data structures

+   10. Write a program that takes an NSArray of NSNumber objects (where each NSNumber represents an integer) and produces a frequency chart that lists each integer and how many times it occurs in the array. Use an NSCountedSet object to construct your frequency counts.

+   11. When the addCard: method is used to add an address card to the address book, who owns that address card? Can any of the information on that card later be changed that would affect the card stored in the address book? Can you think of a safer way to implement the addCard: method?