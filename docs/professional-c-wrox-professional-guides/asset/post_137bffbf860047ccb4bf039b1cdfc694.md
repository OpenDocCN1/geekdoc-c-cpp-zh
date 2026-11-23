
Doxygen recognizes the C++ syntax and special comment directives such as @param and @return to generate customizable output. An example of a Doxygen-generated HTML class reference is shown in Figure 5-1.

Automatically generated documentation like the file shown in Figure 5-1 can be helpful during development because it allows developers to browse through a high-level description of classes and their relationships. Your group can easily customize a tool like Doxygen to work with the style of comments that you have adopted. Ideally, your group would set up a machine that builds documentation on a daily basis.

![](img/54b594caaf7430c479dc1b5dd490a4e6_150_0.png)

## Ad Hoc Comments

Most of the time, you use comments on an as-needed basis. Here are some guidelines for comments that appear within the body of your code.

- Do your best to avoid offensive or derogatory language. You never know who might look at your code some day.
- Liberal use of inside jokes is generally considered okay. Check with your manager.
- Reference bug numbers or feature IDs when possible.
- Include your initials and the date if you think somebody might want to follow up on the comment with you in the future.
- Resist the temptation to include somebody else’s initials and the date to avoid having to take responsibility for the code. This could get you fired.
- Remember to update your comments when you update the code. Nothing is more confusing than code that is fully documented with incorrect information.
- If you use comments to separate a function into sections, consider whether the function might be broken into multiple, smaller functions.

## Self-Documenting Code

Well-written code doesn’t always need abundant commenting. The best code is written to be readable. If you find yourself adding a comment for every line, consider whether the code could be rewritten to better match what you are saying in the comments. Remember that C++ is a language. Its main purpose is to tell the computer what to do, but the semantics of the language can also be used to explain its meaning to a reader.

Another way of writing self-documenting code is to break up, or decompose, your code into smaller pieces. Decomposition is covered in detail in the material that follows.

> Good code is naturally readable and only requires comments to provide useful additional information.

### Comments in This Book

The code examples you will see in this book often use comments to explain complicated code or to point things out to you that may not be evident. We usually omit any prefix comments and fixed-format comments to save space, but we wholeheartedly advocate their inclusion in professional C++ projects.

## DECOMPOSITION

Decomposition is the practice of breaking up code into smaller pieces. There is nothing more daunting in the world of coding than opening up a file of source code to find 300-line functions and massive nested blocks of code. Ideally, each function or method should accomplish a single task. Any subtasks of significant complexity should be decomposed into separate functions or methods. For example, if somebody asks you what a method does and you answer “First it does A, then it does B; then, if C, it does D; otherwise, it does E,” you should probably have separate helper methods for A, B, C, D, and E.

Decomposition is not an exact science. Some programmers will say that no function should be longer than a page of printed code. That may be a good rule of thumb, but you could certainly find a quarter-page of code that is desperately in need of decomposition. Another rule of thumb is whether the code is long or short, if you squint your eyes and look at the format of the code without reading the actual content, it shouldn’t appear too dense in any one area. For example, Figures 5-2 and 5-3 show code that has been purposefully blurred so that you can’t read the content. It should be obvious that the code in Figure 5-3 has better decomposition than the code in Figure 5-2.

![](img/54b594caaf7430c479dc1b5dd490a4e6_151_0.png)

![](img/54b594caaf7430c479dc1b5dd490a4e6_151_1.png)

### Decomposition through Refactoring

Sometimes when you've had a few coffees and you're really in the programming zone, you start coding so fast that you end up with code that does exactly what it's supposed to do, but is far from pretty. All programmers do this from time to time. Short periods of vigorous coding are sometimes the most productive times in the course of a project. Dense code also arises over the course of time as code is modified. As new requirements and bug fixes emerge, existing code is amended with small modifications. The computing term *crust* refers to the gradual accumulation of small amounts of code that eventually turns a once-elegant piece of code into a mess of patches and special cases.

Refactoring is the act of restructuring your code. The following are a couple of example techniques that you can use to refactor your code. Consult a refactoring book listed in Appendix B to get a more comprehensive list.

- Techniques that allow for more abstraction:
  - **Encapsulate Field:** Make a field protected and give access to it with getter and setter methods.
  - **Generalize Type:** Create more general types to allow for more code sharing.
- Techniques for breaking code apart into more logical pieces:
  - **Extract Method:** Turn part of a larger method into a new method to make it easier to understand.
  - **Extract Class:** Move part of the code from an existing class into a new class.
- Techniques for improving names and the location of code:
  - **Move Method or Move Field:** Move to a more appropriate class or source file.
  - **Rename Method or Rename Field:** Change the name to better reveal its purpose.
  - **Pull Up:** In OOP, move to a superclass.
  - **Push Down:** In OOP, move to a subclass.

Whether your code starts its life as a dense block of unreadable crud or it just evolves that way, refactoring is necessary to periodically purge the code of accumulated hacks. Through refactoring, you revisit existing code and rewrite it to make it more readable and maintainable. Refactoring is an opportunity to revisit the decomposition of code. If the purpose of the code has changed or if it was never decomposed in the first place, when you refactor the code, squint at it and determine if it needs to be broken down into smaller parts.

### Decomposition by Design

If you use modular decomposition and approach every module, method, or function by considering what pieces of it you can put off until later, your programs will generally be less dense and more organized than if you implemented every feature in its entirety as you coded.

Of course, we still advocate that you do some design of your program *before* jumping into the code.

### Decomposition in This Book

You will see decomposition in many of the examples in this book. In many cases, we refer to methods for which we don't show the implementations because they are not relevant to the example and would take up too much space.

## NAMING

Your computer doesn't care at all what you name your variables and functions. The compiler and linker also don't care about how you name things as long as the names don't result in conflicts with other variables or functions. Names exist only to help you and your fellow programmers work with the individual elements of your program. Given this purpose, it is surprising how often programmers use unspecific or inappropriate names in their programs.

### Choosing a Good Name

The best name for a variable, method, function, or class accurately describes the purpose of the item. Names can also imply additional information, such as the type or specific usage. Of course, the real test is whether other programmers understand what you are trying to convey with a particular name.

There are no set-in-stone rules for naming other than the rules that work for your organization. However, there are some names that are rarely appropriate. The following table shows some names at the two extreme ends of the naming continuum.

| GOOD NAMES | BAD NAMES |
|---|---|
| srcName, dstName | thing1, thing2 |
| Distinguishes two objects | Too general |
| gSettings | globalUserSpecificSettingsAndPreferences |
| Conveys global status | Too long |
| mNameCounter | mNC |
| Conveys data member status | Too obscure, concise |
| performCalculations() | doAction() |
| Simple, accurate | Too general, imprecise |
| mTypeString | _typeSTR256 |
| Easy on the eyes | A name only a computer could love |
| mWelshRarebit | mHateLarry |
| Good use of inside joke | Inappropriate inside joke |

The previous table mentioned mNC. As a member variable this is too obscure and too concise. However, short names are allowed for local variables with a very limited scope. For example:

```csharp
if (bError) {
    CString s;
    s.Format(...);
    AfxMessageBox(s);
}
```
