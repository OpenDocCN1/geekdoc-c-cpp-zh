an external utility. All editions of Visual Studio 2017 (including the Community edition) have the capability to carry out static code analysis from within the IDE.

The Code Analysis tab, as shown in Figure 6-23, can be used to enable code analysis as part of the build process.

![](bbox=[0.11, 0.21, 0.88, 0.65])

# FIGURE 6-23

When the Enable Code Analysis on Build checkbox is checked, then code analysis will be performed automatically for each build. Alternatively, you can right-click a project and select Analyze . Run Code Analysis on Solution or Analyze . Run Code Analysis on the current project.

The basic unit of definition in code analysis is a rule. A rule consists of a specific criterion that needs to be met in order for the rule to pass. For instance, a rule might be something like “a variable has been declared but never used” or “the result of an expression is always null.”