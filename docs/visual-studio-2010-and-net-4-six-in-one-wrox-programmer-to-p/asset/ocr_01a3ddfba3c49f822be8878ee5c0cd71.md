```
Set(ByVal value As String)
    _Name = value
    PropertyChanged("Name", value)
End Set
End Property
```

What if you could create a lot of properties with these semantics by only typing their names? Well, you can if you use code snippets!

Early versions of Visual Studio did not include any features that could prevent developers from having to do this kind of repetitive work. One of the most requested features was adding some tool into Visual Studio that was capable of creating code based on some template mechanism in order to simplify typing. Code completion helped a lot, because it could save from every second keystroke, but it was not efficient enough.

Visual Studio 2005 introduced the concept of code snippets. The idea behind this concept was (in satisfying the wishes of the community) to enable developers to declare a template of code, and then use it as many times as they wanted in their source code files. A template had zero, one, or more placeholders that could be changed by users — a change in one place altered all the placeholder's occurrences in the template. This concept was successful in compensating the feature developers, compensation that was missed in the two early .NET-related versions of Visual Studio.

Code snippets are easy-fitting tools for developers who are fastidious about spending their time on useful things. This chapter provides details that that will help you learn about code snippets. After reading this chapter, you will be familiar with the following:

+   Understanding the concept of code snippets. — This chapter provides a brief explanation about what code snippets are, and how to use them. You will also learn about a few language-dependent snippet features that highlight differences between the C# code editor and the Visual Basic Editor.

+   Creating code snippets. — You will create a very simple snippet and integrate it with the Visual Studio integrated development environment (IDE), and learn about the details of a file format to define a code snippet.

+   Managing code snippets. — During your everyday work, you may use not only one, but more programming languages, and a few dozen code snippets. In this chapter, you will look at how snippets are stored on your computer, and learn how to use the Code Snippets Manager to manage them.

Toward the end of this chapter, you will learn about a few advanced features and extension opportunities, as well as a few great community tools to help you with code snippet development.

# UNDERSTANDING CODE SNIPPETS

The concept behind code snippets is simple and powerful. Snippets are source code pieces that may range from one character to pages of text, and can be easily inserted into the code. The code to be inserted is defined with a template mechanism that allows defining placeholders and changing them