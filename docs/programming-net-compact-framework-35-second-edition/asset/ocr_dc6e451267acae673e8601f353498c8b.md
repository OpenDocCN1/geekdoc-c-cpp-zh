+   1. Retrieve data into the application.
+   2. Modify data within the application.
+   3. Submit data changes to the server.
+   4. The server does not apply the changes if the data on the server has been modified since it was read by the application.

For instance, the following RDA scenario causes one update to overlay another.

+   08:00 Client A pulls data from the server.
+   08:00 Client B pulls data from the server.
+   12:00 Client A updates row X on device A.
+   12:00 Client B updates row X on device B.
+   18:00 Client A pushes updates to the server.
+   19:00 Client B pushes updates to the server.

Client B's update overlays Client A's update. No warning, error, exception, or conflict occurs.

The following change to the scenario causes B's update to fail.

+   12:00 Client A deletes row X.

In the new scenario, there is no row X on the server at 19:00, and B's update fails. When this failure occurs, RDA logs the failure in the local database. It is up to the client application to make whatever changes to local data that it feels are appropriate and to notify the user of the failure.

# 8.3.2 Programming for RDA

The primary ADO.NET class for RDA programming is SqlCeRemoteDataAccess. This class has three methods, corresponding to the three capabilities mentioned earlier (SubmitSQL, Pull, and Push), plus additional methods inherited from its base classes. It also has a set of properties for providing connection information. Table 8.1 lists the main methods and properties of the SqlCeRemoteDataAccess class.