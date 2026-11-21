I also added a chapter that describes the services I use from a PC.

Finally, I added two appendices: Coding Conventions and a µC/OS-II Quick Reference.

# Removed Chapters

I decided to remove the chapter on porting µC/OS to µC/OS-II because very few people are still using µC/OS because µC/OS-II offers so much more.

I also removed the appendix on HPLISTC because most good code editors allow you to neatly print source listings.

# Removed Code Listings

I decided to remove the code listings that were found in Appendices A, B, and C. I have three reasons for removing the listings. First, this edition contains over 150 pages of new material. If I were to leave the listings in the appendices, this book would exceed 750 pages and would be a monster to carry around (it's already big as it is). The second reason is that the code comes on the companion CD, and it's better to refer to the code using a computer anyway. Also, the code is already described in the book, so the appendices were a duplication of the code. Finally, like any piece of software, µC/OS-II is subject to changes and upgrades. Because of this, the listings in the appendices become obsolete over time and thus have little value.

# Additional Services

The code for µC/OS-II is basically the same as the previous edition, except for the addition of new services. The previous edition contained the following services:

+   - Time management
+   - Binary and counting semaphores
+   - Message mailboxes
+   - Message queues
+   - Fixed-sized memory block manager

This new edition adds:

+   - Mutual exclusion semaphores (mutexes)
+   - Event flags

# More Examples

In some of the chapters, I added examples on how you can use the services described.

# New Structure

I rearranged the structure of the book to make it much more usable. I found that the way the code was described was cumbersome, and I decided to completely redo it. You should notice that when I reference a specific element in a figure, I use the letter F followed by the figure number. The number in parenthese following the figure number represents a specific element in the figure to which I am