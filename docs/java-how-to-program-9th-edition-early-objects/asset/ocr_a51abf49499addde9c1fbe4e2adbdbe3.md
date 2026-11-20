which marks the seat as taken in the database. The parameter *number* is replaced with the value of seat. Method reserve returns true (line 49) to indicate that the reservation was successful. If there are no matching seats, or if an exception occurred, method reserve returns false (lines 52, 57, 62 and 75) to indicate that no seats matched the user's request.

# 31.10.2 Creating a Web Application to Interact with the Reservation Service

This section presents a ReservationClient JSF web application that consumes the Reservation web service. The application allows users to select “Aisle”, “Middle” or “Window” seats in “Economy” or “First” class, then submit their requests to the web service. If the database request is not successful, the application instructs the user to modify the request and try again. The application presented here was built using the techniques presented in Chapters 29–30. We assume that you’ve already read those chapters and thus know how to build a Facets page and a corresponding JavaBean.

index.xhtml
index.xhtml (Fig. 31.21) defines two h:selectOneMenus and an h:commandButton. The h:selectOneMenu at lines 16–20 displays all the seat types from which users can select. The one at lines 21–24 provides choices for the class type. The values of these are stored in the seatType and classType properties of the reservationBean (Fig. 31.22). Users click the Reserve button (lines 25–26) to submit requests after making selections from the h:selectOneMenus. Clicking the button calls the reservationBean’s reserveSeat method. The page displays the result of each attempt to reserve a seat in line 28.

```
<?xml version="1.0" encoding="UTF-8" ?>
<!-- Fig. 31.21: index.xhtml -->
<!-- Facets page that allows a user to select a seat -->
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"
xmlns:h="http://java.sun.com/jsf/html"
xmlns:f="http://java.sun.com/jsf/core">
<head>
<title>Airline Reservations</title>
</head>
<body>
<h:form>
<h3>Please select the seat type and class to reserve:</h3>
<h:selectOneMenu value="#{reservationBean.seatType}">
<f:selectItem itemValue="Aisle" itemLabel="Aisle" />
<f:selectItem itemValue="Middle" itemLabel="Middle" />
<f:selectItem itemValue="Window" itemLabel="Window" />
</h:selectOneMenu>
<h:selectOneMenu value="#{reservationBean.classType}">
<f:selectItem itemValue="Economy" itemLabel="Economy" />
<f:selectItem itemValue="First" itemLabel="First" />
</h:selectOneMenu>
```

Fig. 31.21 | Facets page that allows a user to select a seat. (Part 1 of 2.)