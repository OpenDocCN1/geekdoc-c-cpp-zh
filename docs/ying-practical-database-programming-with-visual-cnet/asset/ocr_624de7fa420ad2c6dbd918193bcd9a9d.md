a very detailed discussion about the Standard Query Operator methods. Refer to that section to get more details for those methods and their implementations.

In general, we recommend query syntax because it is usually simpler and more readable; however, there is no semantic difference between method syntax and query syntax. In addition, some queries, such as those that retrieve the number of elements that match a specified condition, or that retrieve the element that has the maximum value in a source sequence, can only be expressed as method calls. The reference documentation for the Standard Query Operators in the System.Linq namespace generally uses method syntax. Therefore, even when getting started writing LINQ queries, it is useful to be familiar with how to use method syntax in queries and in query expressions themselves.

We have discussed the Standard Query Operator with quite few examples using the method syntax in Sections 4.1.3 and 4.1.4. Refer to those sections to get a clear picture of how to create and use method syntax to directly call SQO methods to perform LINQ queries. In this section, we just give an example to illustrate the different format using the query syntax and the method syntax for a given data source.

Create a new C# console project named QueryMethodSyntax. Open the code window of this new project and enter the codes shown in Figure 4.32 into this code window.

![](bbox=[0.206, 0.433, 0.903, 0.933])

Figure 4.32 Coding for the example project QueryMethodSyntax.