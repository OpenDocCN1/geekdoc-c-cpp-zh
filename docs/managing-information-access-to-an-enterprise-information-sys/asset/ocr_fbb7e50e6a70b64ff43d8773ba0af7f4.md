The previous steps defined a role which has the right to access Web services. Now, you need to define who can play the WebServicesClient role. Notice that the following configuration should be changed during deployment procedures to meet the security policy of the target environment.

+   1. In the J2EE hierarchy view, find the EAR file that contains the Web services module and double select it.
+   2. Select the Security tab (see Figure 7-10).

![](bbox=[0.27, 0.25, 0.84, 0.5])

Figure 7-10 EAR Deployment Descriptor Editor: Security tab

+   3. Click Gather... to gather the security roles defined in the modules owned by the EAR project.
+   4. When the WebServicesClient role has appeared, select it and select All authenticated users under the WebSphere Bindings section. With this selection, all valid users in the WebSphere registry are authorized to use the Web service.
+   5. Save the deployment descriptor and close the editor.

Now, the Web services are secured using the HTTPS protocol, and the users are authenticated against the WebSphere registry.

# 7.5.3 Transactions

One of the most important concepts in information technology is the transaction concept. Broadly speaking, the transaction concept is the basic capability of a system to execute a set of operations in an assured and safe manner.