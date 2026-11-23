advantage: when you start working with them, you can only either keep going until you have that mental breakthrough you're looking for, or you can drop them. There's no in-between.

With functional programming in C#, there's a lot of in between. In fact, in between is often the name of the game. The C# language and the .NET platform are a hybrid world today, and sticking to one true path is never going to deliver optimal results.

You need to decide how you want to write code for each little part, module, and unit, and you need to revisit your decisions again and again to confirm you're doing the right thing. The advantage of hybrid platforms is that they give you flexibility. They allow you to choose and adjust your tools so you can do the best job possible. At the same time, these characteristics are also the greatest disadvantages of hybrid platforms. If you're not prepared to make an informed decision, you are losing the flexibility advantage!

# REFACTORING

A very large part of all the code that programmers work on exists already. Even on the .NET platform, code has been written now for almost ten years. More importantly, a large part of the code that was written in the C# language isn't really new code. It's new in that it was written from scratch in C#, but it was following the exact same ideas that the programmers used before they started writing C# code. These are the basic ideas of object oriented systems, patterns ranging from simple class hierarchy structures to enterprise-level multitier data exchange, ideas that were favored on platforms like MFC, Java, Delphi, and many others.

Refactoring — that is, the process of making structural code changes to promote reuse and maintainability — is a necessity for many reasons. Every programmer refactors continually, which can be a healthy evolutionary process that leads to better software quality over time. Modern software development methodologies such as Agile approaches favor refactoring as a prescribed technique to be used during the development cycle. “Red, Green, Refactor” is sometimes called the mantra of test-driven development (TDD).

The core of refactoring is the idea of making changes to existing code without changing the outcome of that code. You can look at this from far away or close up, and the definition may change a bit. While you are refactoring the content of a single method, for example, the outcome you're aiming not to change may be the return type and value of the method. On the other hand, you can also refactor a larger system, in which case the mesh of single methods and their return types and values may well be subject to change. Whatever you do, you need to make sure that your goal of leaving the outcome unchanged is reached, which usually involves automated testing on many different levels.

This book won't cover any more about refactoring in general. There're many publications available about that topic. In the context of functional programming ideas in C#, the important points are these:

+   - You refactor anyway.
+   - Refactoring is a well-defined idea with associated techniques that make it a safe practice.
+   - Refactoring is the perfect vehicle for you to start applying functional ideas selectively to particular parts of your code while making sure nothing is broken.