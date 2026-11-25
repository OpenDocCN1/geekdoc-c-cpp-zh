be maintained and supported both by you, as the customer's demands change, and also by others after you leave the project.

Although it doesn't matter which style you adopt, it is important to adopt a consistent coding style. A consistent style makes it easier to guess what you meant by a particular part of the code, and you avoid having to look up whether you spelled the function with an initial cap the last time you invoked it.

The following guidelines just one way of doing things, but they've been tested by personal experience. You can just as easily devise up your own, but these will get you started.

Though Ralph Waldo Emerson said, "Foolish consistency is the hobgoblin of small minds," Emerson never had to deliver a 100,000-line C++ web application program on deadline. Having some consistency in your code is a good thing. It makes your life, and the life of your co-workers, easier if you follow the style of your group. That doesn't mean the style has to be permanently fixed (improvements and new ideas come along all the time), but the consistency makes it easier for everyone to work together.

Understand that there are many different styles, and you can run into serious disagreements on the following topics. Remember that these are guidelines, not absolutes.

# Braces

How to align braces can be the most controversial topic between C and C++ programmers. Here are the tips I suggest:

+   Matching braces should be aligned vertically.

+   The outermost set of braces in a definition or declaration should be at the left margin. Statements within should be indented. All other sets of braces should be in line with their leading statement.

+   For really long blocks, you should put a comment after the close brace identifying the purpose of the block. When you look at the close brace and are not sure where the open brace is, that is a "really long block." For example:

```
if (condition == true)
{
    // many lines of code including other blocks
    // many lines of code including other blocks
    // many lines of code including other blocks
} // if (condition == true)
```