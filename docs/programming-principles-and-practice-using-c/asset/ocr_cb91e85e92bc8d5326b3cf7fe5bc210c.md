the complexity implied by natural languages. What is written as 12.35 in English will be conventionally represented as 12,35 in most other European languages. Naturally, the C++ standard library provides facilities for dealing with that and many other natural-language-specific aspects of I/O. How do you write Chinese characters? How do you compare strings written using Malayalam characters? There are answers, but they are far beyond the scope of this book. If you need to know, look in more specialized or advanced books (such as Langer, *Standard C++ IOStreams and Locales*, and Stroustrup, *The C++ Programming Language*) and in library and system documentation. Look for *locale*; that’s the term usually applied to facilities for dealing with natural language differences.

Another source of complexity is buffering: the standard library iostreams rely on a concept called *streambuf*. For advanced work – whether for performance or functionality – with iostreams these iostreambufs are unavoidable. If you feel the need to define your own iostreams or to tune iostreams to new data sources/sinks, see Chapter 21 of *The C++ Programming Language* by Stroustrup or your system documentation.

When using C++, you may also encounter the C standard `printf()`/`scanf()` family of I/O functions. If you do, look them up in §27.6, §B.10.2, or in the excellent C textbook by Kernighan and Ritchie (*The C Programming Language*) or one of the innumerable sources on the web. Each language has its own I/O facilities; they all vary, most are quirky, but most reflect (in various odd ways) the same fundamental concepts that we have presented in Chapters 10 and 11.

The standard library I/O facilities are summarized in Appendix B. The related topic of graphical user interfaces (GUIs) is described in Chapters 12–16.

# Drill

+   1. Start a program called `Test_output.cpp`. Declare an integer `birth_year` and assign it the year you were born.
+   2. Output your `birth_year` in decimal, hexadecimal, and octal form.
+   3. Label each value with the name of the base used.
+   4. Did you line up your output in columns using the tab character? If not, do it.
+   5. Now output your age.
+   6. Was there a problem? What happened? Fix your output to decimal.
+   7. Go back to 2 and cause your output to show the base for each output.
+   8. Try reading as octal, hexadecimal, etc.:
+      `cin >> a >> oct >> b >> hex >> c >> d;`
+      `cout << a << '\t' << b << '\t' << c << '\t' << d << '\n';`
+      Run this code with the input