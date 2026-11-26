After a long wait, sometimes so long on a slow machine that it times-out, in which case just redo the creation, we now have a web application and anonymous access has been specified for it. The next steps create a top-level site:

+   1. From the Central Administration main page (or the Applications Management page), in the center of it, is a Create Site Collections link. Click it.
+   
+   2. Make sure the web application listed at the top of the page is the one you want to use; otherwise change it. Give the top-level site a name (I used Anonymous Website and specified AnonWebSite for the URL).
+   
+   3. Select Team Site.
+   
+   4. Specify Administrator as the Primary Site Collection administrator. (Note that the site collection administrator could be anyone. For a site created for the Personnel department, it would be useful if it were someone within the department and not you. In this case of a site for anonymous access, however, the administrator of the server is fine.)
+   
+   5. Note in passing that each site collection has its own set of (different) quotas but only if you have already created a separate quota template. Here we have only one listed.
+   
+   6. Click OK.
+   
+   7. The site is created and can be accessed via http://spf1:<portnumber>. (Mine is 42641, so http://spf1:42641 is what I can see.)

Q. I already have a web application, and I didn’t specify anonymous access when I created it. How can I do so now?

A. Complete the following steps:

+   1. Go to Central Administration > Manage web applications (in the Application Management section).
+   
+   2. Select the web application that you want anonymous access to be allowed for.
+   
+   3. Select Authentication Providers in the ribbon.
+   
+   4. Select (usually) Default, and the Anonymous Access section should be visible on the page. (Then refer to the beginning of this hour for how to say what anonymous users an do.)