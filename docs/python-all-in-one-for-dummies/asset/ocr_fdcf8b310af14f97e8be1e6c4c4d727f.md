To use it, replace object with the object type with which you're seeking help. For example, to get help with str objects (strings, which come from the str class) enter this command at the Python prompt:

```
help(str)
```

The output will be more substantial information about the topic in the parentheses. For example, whereas dir(str) lists the names of attributes of that type, help(dir) provides more detail about each item. For example, dir(str) tells you that there's a thing called capitalize in the str class, but help(dir) tells you a bit more about it, as follows:

```
capitalize(self, /)
Return a capitalized version of the string.

More specifically, make the first character have upper case and the rest lower case.
```

The word self just means that whatever word you pass to capitalize is what gets capitalized. The / at the end tells you that items listed before the slash are positional only, meaning that you can't use keyword arguments with them.

![](bbox=[0.16, 0.47, 0.22, 0.53])

When you've finished viewing help, you don't have to scroll to the end to get back to the prompt. Simply press Ctrl+C.

When you do need more information and examples, the internet is your best bet. For example, you can use Google, Bing, or any search engine to search for the word python followed by whatever topic or function you're interested in. For example, searching for

```
python capitalize
```

provides links to lots of different resources for learning about the capitalize function of the str object, including examples of its use. If you're using AI, be it Copilot, Bard, ChatGPT, or whatever, you can ask for help and examples. For example try the prompt tell me about Python str.capitalize() or something along those lines.

A good (albeit technical) resource for the Python standard library is the standard library documentation itself. This information is always available at https://docs.python.org/ usually under the Library Reference link. But even that wording may change, so if in doubt, just do a web search for python standard library. Be forewarned that the library is huge and technical, so don't expect to understand it right off the bat. Instead, use it as an ongoing resource to learn about things that interest you as your knowledge of Python develops.