# Many-to-Many Relationships

The many-to-many relationship sometimes causes problems in practical examples of normalized databases—so much so that you may see tables representing many-to-many relationships broken into a series of one-to-many relationships. In a many-to-many relationship, the key value of one table can appear many times in a related table. So far, that just sounds like a one-to-many relationship, but there’s the curveball: The opposite is also true, meaning that the primary key from that second table can also appear many times in the first table.

Think of such a relationship this way, using the example of students and classes: A student has an ID and a name. A class has an ID and a name. A student usually takes more than one class at a time, and a class always contains more than one student, as you can see in Figure 16.5.

![](bbox=[0.09, 0.36, 0.89, 0.56])

FIGURE 16.5 Students take classes, and classes contain students.

As you can see, this sort of relationship does not present an easy method for relating tables. Your tables could look like Figure 16.6, seemingly unrelated.

![](bbox=[0.09, 0.67, 0.51, 0.77])

FIGURE 16.6 The students table and the classes table, unrelated.

To make the theoretical many-to-many relationship a reality, you create an intermediate table, one that sits between the two tables and essentially maps them together. You might build such a table similar to the one in Figure 16.7.