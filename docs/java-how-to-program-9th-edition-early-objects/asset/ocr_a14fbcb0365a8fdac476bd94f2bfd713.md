web applications to consume web services. In this section, we present an airline reservation web service that receives information regarding the type of seat a customer wishes to reserve and makes a reservation if such a seat is available. Later in the section, we present a web application that allows a customer to specify a reservation request, then uses the airline reservation web service to attempt to execute the request.

# 31.10.1 Creating the Reservation Database

Our web service uses a reservation database containing a single table named Seats to locate a seat matching a client’s request. Review the steps presented in Section 30.2.1 for configuring a data source and the addressbook database used in this example. Create a data source named jdbc/reservation. This chapter’s examples directory contains the Seats.sql SQL script to create the seats table and populate it with sample data. The sample data is shown in Fig. 31.19.

| number | location | class | taken |
|---|---|---|---|
| 1 | Aisle | Economy | 0 |
| 2 | Aisle | Economy | 0 |
| 3 | Aisle | First | 0 |
| 4 | Middle | Economy | 0 |
| 5 | Middle | Economy | 0 |
| 6 | Middle | First | 0 |
| 7 | Window | Economy | 0 |
| 8 | Window | Economy | 0 |
| 9 | Window | First | 0 |
| 10 | Window | First | 0 |

Fig. 31.19 | Data from the seats table.

# Creating the Reservation Web Service

You can now create a web service that uses the Reservation database (Fig. 31.20). The airline reservation web service has a single web method—reserve (lines 23–78)—which searches the Seats table to locate a seat matching a user’s request. The method takes two arguments—a String representing the desired seat type (i.e., “Window”, “Middle” or “Aisle”) and a String representing the desired class type (i.e., “Economy” or “First”). If it finds an appropriate seat, method reserve updates the database to make the reservation and returns true; otherwise, no reservation is made, and the method returns false. The statements at lines 34–39 and lines 45–48 that query and update the database use objects of JDBC types ResultSet and PreparedStatement.

> **Software Engineering Observation 31.1**
> 
> Using PreparedStatements to create SQL statements is highly recommended to secure against so-called SQL injection attacks in which executable code is inserted into SQL code.
> 
> The site www.owasp.org/index.php/Preventing_SQL_Injection_in_Java provides a summary of SQL injection attacks and ways to mitigate against them.