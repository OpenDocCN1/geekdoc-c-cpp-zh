# Figure 7. Exception generated, on checkout, as a consequence of the server erroneously accepting an invalid country name during a much earlier user profile change

![](bbox=[0.265, 0.174, 0.763, 0.413])

# Table 5. Input from Tester - The start and end points

| Test URI (Input URI) | http://localhost:8080/jspcart/admin/users/Edit.jsp?txtEmailAddress=12345@g12345 |
| Target URI | http://localhost:8080/jspcart/admin/users/List.jsp |

user, especially as they are trying to complete a financial transaction. These sort of errors directly impact the user's perception of the competence and trustworthiness of Web-sites (Ofuonye et al, 2008) and the-ite impact could be that they take their business elsewhere.

of the source code: a simple form with a few parameters and some default values. No client-side restrictions are imposed. Table 7 shows the input and target URI, with Table 8 providing the test cases for the form parameters.

# Test Scenario 3: Cross-Site Scripting Failures

This test case evaluates the sites vulnerabilities to cross-site scripting faults. Listing 3 shows part

# Listing 3. The Client-Side Code for the Form Under Test

```
<FORM action="Edit.jsp"
method="POST">
<input type=hidden
```

# Table 6. Form parameters for the Test URI – Invalid country

| Form Parameter | Test Data |
|---|---|
| txtEmailAddress | tester.sqa@gmail.com |
| txtCountry | Afzzzzzzzzzzz |