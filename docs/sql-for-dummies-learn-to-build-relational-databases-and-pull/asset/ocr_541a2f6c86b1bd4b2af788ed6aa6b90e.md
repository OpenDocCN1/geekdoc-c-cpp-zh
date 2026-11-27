Your SQL implementation may not support all the data types that I describe in this section. Furthermore, your implementation may support nonstandard data types that I don't describe here. (Your mileage may vary, and so on. You know the drill.)

# Null Values

If a database field contains a data item, that field has a specific value. A field that does not contain a data item is said to have a null value. Keep in mind that

+   - In a numeric field, a null value is not the same as a value of zero.
+   - In a character field, a null value is not the same as a blank.

Both a numeric zero and a blank character are definite values. A null value indicates that a field's value is undefined — its value is not known.

A number of situations exist in which a field may have a null value. The following list describes a few of these situations and gives an example of each:

+   - The value exists, but you don't know what the value is yet. You set NUMBER to null in the Lifeforms row of the Exoplanets table before astronomers have discovered unequivocal evidence of life beyond our solar system in the Milky Way galaxy.
+   - The value doesn't exist yet. You set TOTAL_SOLD to null in the SQL For Dummies, 8th Edition row of the BOOKS table because the first set of quarterly sales figures is not yet reported.
+   - The field isn't applicable for this particular row. You set SEX to null in the C3PO row of the EMPLOYEE table because C3PO is a droid that has no gender. (You knew that.)
+   - The value is out of range. You set SALARY to null in the Oprah Winfrey row of the EMPLOYEE table because you designed the SALARY column as type NUMERIC (8,2) and Oprah's contract calls for pay in excess of $999,999.99. (You knew that too.)

A field can have a null value for many different reasons. Don't jump to any hasty conclusions about what any particular null value means.

# Constraints

Constraints are restrictions that you apply to the data that someone can enter into a database table. You may know, for example, that entries in a particular numeric column must fall within a certain range. If anyone makes an entry