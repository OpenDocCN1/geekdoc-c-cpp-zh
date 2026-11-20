![](bbox=[0.19, 0.06, 0.64, 0.27])

FIGURE 6-1 Select Object Types page

5. In the Securables box, choose a securable. In the Permissions area, specify the permissions you want to grant on the securable. For example, in Figure 6-2, the Alter, Insert, and Select privileges have been granted on the Person.Address table.

![](bbox=[0.19, 0.4, 0.67, 0.75])

FIGURE 6-2 Role securables

You use the CREATE ROLE statement to create flexible roles. For example, to create a role named Beta-Role in the AdventureWorks2012 database, issue the statement:

```
CREATE ROLE [Beta-Role]
```