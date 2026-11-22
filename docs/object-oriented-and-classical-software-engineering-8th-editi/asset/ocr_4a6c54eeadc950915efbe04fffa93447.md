# FIGURE 17.22 An activity diagram for a computer assembly company.

![](bbox=[0.22, 0.09, 0.58, 0.54])

Activity diagrams are useful for modeling businesses where a number of activities are carried out in parallel. For example, consider a company that assembles computers as specified by the customer. As shown in the activity diagram of Figure 17.22, when an order is received, it is passed on to the Assembly Department. It is also passed when the Accounts Receivable Department. The order is complete when the computer has been assembled and delivered, and the customer's payment has been processed. Each of the three departments involved, the Assembly Department, the Order Department, and the Accounts Receivable Department, is in its own swimlane. In general, the combination of forks, joins, and swimlanes shows clearly which branches of an organization are involved in each specific activity, which tasks are carried out in parallel, and which tasks have to be completed in parallel before the next task can be started.

# 17.9 Packages

As explained in Section 14.9, the way to handle a large software product is to decompose it into relatively independent packages. The UML notation for a package is a rectangle with a name tag, as shown in Figure 17.23. This figure shows that My Package is a package, but the rectangle is empty. This is a valid UML diagram—the diagram simply models the fact that My Package is a package. Figure 17.24 is more interesting—it shows the contents