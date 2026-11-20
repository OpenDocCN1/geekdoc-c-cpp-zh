```
<h:commandButton value="Submit">
    <f:ajax execute="nameInputText emailInputText phoneInputText"
            render=
            "nameMessage emailMessage phoneMessage resultOutputText"/>
    </h:commandButton>
<h:outputText id="resultOutputText" escape="false"
    value="#{validationBean.response}"/>
</h:form>
</body>
</html>
```

Fig. 30.12 | Ajax enabling the Validation app. (Part 2 of 2)

# Adding id Attributes to Elements

The Facets elements that will be submitted as part of an Ajax request and the Facets elements that will participate in the partial page updates must have id attributes. The h:inputText elements in the original Validation example already had id attributes. These elements will be submitted to the server as part of an Ajax request. We’d like the h:Message elements that show validation errors and the h:outputText element that displays the result to be updated with partial page updates. For this reason, we’ve added id attributes to these elements.

# f:ajax Element

The other key change to this page is at lines 49–53 where the h:commandButton now contains an f:ajax element, which intercepts the form submission when the user clicks the button and makes an Ajax request instead. The f:ajax element’s execute attribute specifies a space-separated list of element ids—the values of these elements are submitted as part of the Ajax request. The f:ajax element’s render attribute specifies a space-separated list of element ids for the elements that should be updated via partial page updates.

# 30.5 Wrap-Up

In this chapter, we built an AddressBook application that allowed a user to add and view contacts. You learned how to insert user input into a Java DB database and how to display the contents of a database on a web page using an h:dataTable JSF element. We also demonstrated how to add Ajax capabilities to JSF web apps by enabling the Validation app from Section 29.7. In Chapter 31, you’ll use NetBeans to create web services and consume them from desktop and web applications.

# Summary

# Section 30.2.1 Setting Up the Database

+   • A data source enables a web app to interact with a database.
+   • In web apps that receive many requests, it’s inefficient to create separate database connections for each request. Instead, you should set up a connection pool (p. 1279) to allow the server to manage a limited number of database connections and share them among requests.