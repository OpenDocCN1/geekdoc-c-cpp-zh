whether the data entry fields can be laid out on the very small screen real estate that is found on a typical mobile phone. There is nothing inherently “small” about a travel expense application; instead, the application design and development teams must work together to do things in a mobile phone way instead of in a desktop way.

Before you can even begin to approach these issues, you must make some decisions about the programming interface (or interfaces) that you are going to use. While the focus of this book is on the .NET Compact Framework, it would be wrong to assume that this is always the best tool for every job. In fact, some situations require an alternative, which is often the Win32 API. Selecting the right API, then, is the next topic we explore.

# 1.1 Selecting an Application Programming Interface

Many development teams struggle with picking an appropriate API. Given the long-term impact of this decision, it is an important issue to address. While we understand the benefits of managed code, it is not the only choice and is certainly not always the best choice for every project. There are no silver bullets, either in software development or in other areas of life.

For you to pick the right tool, you must have some understanding of the available tools. For the sake of completeness, Table 1.2 summarizes the universe of mobile and embedded APIs give you some idea of your deployment options. We have arbitrarily divided the available APIs into four categories, with one column per category. The interesting APIs for most Windows Mobile developers are in the first two columns: “Thick Client APIs” and “Internet APIs.”

The items in Table 1.2 represent a broad set of Microsoft technologies that developers are likely to hear about. We provide this list, in part, to provide background for developers new to Windows Mobile. Not every technology is an exact substitute for every other one.

For building a stand-alone “thick client” application, you have two real choices: Win32 and NETCF. In the discussion that follows, we dig into the more salient features of these APIs, the strengths and weaknesses of each, and when to choose one over the other. You can get the benefits of both APIs through a managed-code feature known as P/Invoke, which allows

1. For a discussion of why there are no silver bullets for software developers, see Fred Brooks’ classic work, The Mythical Man-Month.