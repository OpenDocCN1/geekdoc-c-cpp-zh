Doxygen recognizes the C++ syntax and special comment directives such as @param and @return to generate customizable output. An example of a Doxygen-generated HTML class reference is shown in Figure 5-1.

Automatically generated documentation like the file shown in Figure 5-1 can be helpful during development because it allows developers to browse through a high-level description of classes and their relationships. Your group can easily customize a tool like Doxygen to work with the style of comments that you have adopted. Ideally, your group would set up a machine that builds documentation on a daily basis.

![](bbox=[0.56, 0.1, 0.93, 0.52])

# Ad Hoc Comments

Most of the time, you use comments on an as-needed basis. Here are some guidelines for comments that appear within the body of your code.

+   - Do your best to avoid offensive or derogatory language. You never know who might look at your code some day.
+   - Liberal use of inside jokes is generally considered okay. Check with your manager.
+   - Reference bug numbers or feature IDs when possible.
+   - Include your initials and the date if you think somebody might want to follow up on the comment with you in the future.
+   - Resist the temptation to include somebody else’s initials and the date to avoid having to take responsibility for the code. This could get you fired.
+   - Remember to update your comments when you update the code. Nothing is more confusing than code that is fully documented with incorrect information.
+   - If you use comments to separate a function into sections, consider whether the function might be broken into multiple, smaller functions.

FIGURE 5-1

# Self-Documenting Code

Well-written code doesn’t always need abundant commenting. The best code is written to be readable. If you find yourself adding a comment for every line, consider whether the code could be rewritten to better match what you are saying in the comments. Remember that C++ is a language. Its main purpose is to tell the computer what to do, but the semantics of the language can also be used to explain its meaning to a reader.