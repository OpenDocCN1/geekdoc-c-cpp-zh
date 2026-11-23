Before running the code analysis, you should define the rules that apply. Microsoft defines various rule sets for predefined rules, such as Microsoft Managed Recommended Rules or Microsoft Extended Design Guideline Rules. You can create your own rule set, or define the rule set to use. Even when applying a rule set, you might not agree with some of the rules, which is fine. You can configure the rule set to exclude that rule and/or add custom rules that fit your needs. You can also suppress rules, either on a per-project basis or just with classes or methods where the rule applies. For example, suppose one rule specifies that the spelling of Wrox should match what is used in the namespace. The spell-checking that is used by Visual Studio does not ignore “Wrox.” However, this term should be allowed as a namespace name. To maintain the namespace for this term, you can ignore the rule. When the error comes up with the analysis window, the error message can be selected to be suppressed. Suppression, either with an attribute is added to the identifier where the error occurred or the rule is suppressed globally with the application in GlobalSuppressions.cs:

```
[assembly: System.Diagnostics.CodeAnalysis.SuppressMessage("Microsoft.Naming",
"CA1704:IdentifiersShouldBeSpelledCorrectly", MessageId = "Wrox",
Scope = "namespace", Target = "Wrox.ProCSharp.MEF")]
```

# Code Metrics

Checking code metrics provides information about how maintainable the code is. The code metrics shown in Figure 17-51 display a maintainability index for the complete namespace Wrox.ProCSharp.MEF of 82, and includes details about every class and method. These ratings are color-coded: A red rating, in the range of 0 to 9, means low maintainability; a yellow rating, in the range of 10 to 19, means moderate maintainability; and a green rating, in the range of 20 to 100, means high maintainability. The cyclomatic complexity provides feedback about the different code paths. More code paths means more unit tests are required to go through every option. The depth of inheritance reflects the hierarchy of the types. The greater the number of base classes, the harder it is to find the one to which a field belongs. The value for class coupling indicates how tightly types are coupled, e.g., used with parameters or locals. More coupling means more complexity in terms of maintaining the code.

![](bbox=[0.14, 0.55, 0.86, 0.71])

FIGURE 17-51

# UNIT TESTS

Writing unit tests helps with code maintenance. For example, when performing a code update, you want to be confident that the update won’t break something else. Having automatic unit tests in place helps to ensure that all functionality is retained after code changes are made. Visual Studio 2012 offers a robust unit testing framework.