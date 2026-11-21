# A Create View statement for a view named CustomersMin

```
Create View CustomersMin AS
Select LastName, FirstName, State, Email
From Customers
```

# A Select statement that uses the CustomersMin view

```
Select * FROM CustomersMin
Where State = 'CA'
Order By LastName, FirstName
```

# The virtual table that's created for the Select statement

| LastName | FirstName | State | Email |
|---|---|---|---|
| Molungu | A | AL | A@webmaster@kid.com |
| Artosca | Andrew | MI | AArtosca@ret@Yahoo.com |
| Antony | Abdul | NC | Abdul@07@Minnavi.edu |
| Johnson | Aph | CA | Aph@Eg@master.edu |
| Rose | Alan | FL | Alan@N@YYYGE.net |
| Browning | Albert | GA | Albert@master@irad.com |
| Littrson | Anthony | PA | ALittrson@mastermaster.c |
| Lee | Andrea | NY | Andrea91@webtech@dca.edu |
| Latheef | Andrea c | FL | Andrea c @WGWUdWeb.com |

# The result set that's created from the view

| LastName | FirstName | State | Email |
|---|---|---|---|
| Amarle | Dennis | CA | DAmarle@Swild@Had.com |
| Artula | Jerry I | CA | Jerry I @progildkiY.com |
| Blake | John | CA | John@net@w.edu |
| Bonnana | Iya | CA | IBonnam@radassoc.net |
| Brown | Srikarth | CA | Skarth@Yy@Bduocare.gov |
| Caroll | Sam | CA | Sam91@QSZiQKNne.gov |
| Condron | Michael | CA | Michael@masterRW.com |
| Cuttess | Darald | CA | Darald@DDHYmaster.net |
| Diop | John | CA | JoDiop@webcarame.edu |

# Description

+   - A view consists of a Select statement that's stored with the database. Because views are stored as part of the database, they can be managed independently of the applications that use them.
+   - When you refer to a view, a virtual table is created on the server that represents the view. Then, the result set is extracted from this virtual table. For this reason, a view is also called a *viewed table*.
+   - Views can be used to restrict the data that a user is allowed to access or to present data in a form that's easy for the user to understand. In some databases, users may be allowed to access data only through views.