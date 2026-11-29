+   - Java
+   - C++
+   - Spring
+   - WebApp
+   - An SCA composite

In addition to these possibilities, TIBCO Business Studio™ allows components to be created without specifying the implementation type to allow flexibility during the formative stages of designs. Designers can thus sketch an initial design structure and postpone the decision about the actual technology that will be used to implement the functionality.

# Services

In order to make the functionality of the AccountBalanceManager component accessible, we need to add a service to the component (Figure 6-3). In ActiveMatrix Service Bus, a service is an interface (portType) defined in a WSDL file. Placing the service icon on the boundary of the component associates the service with the component.

Component services are only accessible to other components within the composite. In order to make the service available outside the composite you need to add a service to the composite and then wire it to the component service (Figure 6-4). A composite service is said to be

![](bbox=[0.28, 0.65, 0.79, 0.9])

Figure 6-3: Component with Service