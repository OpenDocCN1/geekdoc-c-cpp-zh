![](bbox=[0.243, 0.078, 0.642, 0.332])

The form enables the user to specify a product ID and retrieve the details of the product from the Northwind database. (You will implement this functionality in a later exercise by using a REST Web service.) The user can also provide a quantity and retrieve a price for buying that quantity of the product. Currently, the buttons on the form do nothing. In the following steps, you will add the necessary code to invoke the HowMuchWillItCost method from the ProductInformation Web service to obtain the cost and then display it.

# Add code to call the Web service in the client application

+   1. On the Project menu, click Add Service Reference.
+   
+   The Add Service Reference dialog box opens. In this dialog box, you can browse for Web services and examine the Web methods that they provide.
+   
+   2. In the Address text box, type http://localhost:4500/ProductInformationService/Service.svc and then click Go.
+   
+   The ProductInformation service appears in the Services box.