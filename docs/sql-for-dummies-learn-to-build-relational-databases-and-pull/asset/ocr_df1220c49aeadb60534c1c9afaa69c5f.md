attribute to one table and other reasons for assigning the same attribute to another table. You must base your judgment on two goals:

+   - The information you want to get from the database
+   - How you want to use that information

When deciding how to structure database tables, involve the future users of the database as well as the people who will make decisions based on database information. If you come up with what you think is a reasonable structure, but it isn't consistent with the way that people will use the information, your system will be frustrating to use at best — and could even produce wrong information, which is even worse. Don't let this happen! Put careful effort into deciding how to structure your tables.

![](bbox=[0.11, 0.235, 0.18, 0.31])

Take a look at an example to demonstrate the thought process that goes into creating a multitable database. Suppose you just established VetLab, a clinical microbiology laboratory that tests biological specimens sent in by veterinarians. You want to track several things, including the following:

+   - Clients
+   - Tests that you perform
+   - Employees
+   - Orders
+   - Results

Each of these entities has associated attributes. Each client has a name, an address, and other contact information. Each test has a name and a standard charge. Each employee has contact information as well as a job classification and pay rate. For each order, you need to know who ordered it, when it was ordered, and what test was ordered. For each test result, you need to know the outcome of the test, whether the results were preliminary or final, and the test order number.

# Step 3: Defining tables

Now you want to define a table for each entity and a column for each attribute. Table 5-1 shows how you may define the VetLab tables I introduce in the previous section.