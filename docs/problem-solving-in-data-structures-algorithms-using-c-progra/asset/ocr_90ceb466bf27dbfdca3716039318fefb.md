# Zomato

# Use Case

+   1. Given a location, the list of hotels in that locality needs to be displayed.
+   2. Given a hotel name that hotel's rating, review, and menu need to be displayed
+   3. There should be some option to find if a delivery option is there in the hotel.
+   4. There should be some option to select a hotel on veg/non-veg category.
+   5. There should be some option to select hotels, which serve alcohol.
+   6. The user should be able to add reviews, add personal ratings to the hotels.
+   7. The user has some account or can access as guest.
+   8. Users/Admin should be able to add new hotels to the system.

# Constraints

+   1. A number of queries per second suppose 100 queries per second.
+   2. There are more reads than writes.
+   3. 90% of the time there is read operation and only 10% of the time there is a write operation.
+   4. 100 * 60 * 60 * 24 = 8,640,000

# Basic Design

![](bbox=[0.405, 0.655, 0.555, 0.815])

The scalability will be same as that of the examples explained above in the case of basic Facebook. Same concept of redundancy, load balancing,