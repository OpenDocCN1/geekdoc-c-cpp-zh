# ## Join (Join Purpose)

A join of two data sources is the association of objects in one data source with objects that share a common attribute in another data source. Joining is an important operation in queries that target data sources whose relationships to each other cannot be followed directly. In object-oriented programming, this could mean a correlation between objects that is not modeled, such as the backward direction of a one-way relationship. An example of a one-way relationship is a Customer class that has a property of type City, but the City class does not have a property that is a collection of Customer objects. If you have a list of City objects and you want to find all the customers in each city, you could use a join operation to find them.

The join methods provided in the LINQ framework are Join and GroupJoin. These methods perform equijoins, or joins that match two data sources based on the equality of their keys. In relational database terms, Join implements an inner join, a type of join in which only those objects that have a match in the other data set are returned. The GroupJoin method has no direct equivalent in relational database terms, but it implements a superset of inner joins and left outer joins. A left outer join is a join that returns each element of the first (left) data source, even if it has no correlated elements in the other data source. An example coding of using this operator is shown in Figure 4.6.

The issue is that we want to query all courses (course_id) taught by the selected faculty from the Course table based on the faculty.name. But the problem is that there is no faculty_name column in the Course table, and only the faculty_id is associated with related course_id. Therefore we have to get the faculty_id from the Faculty table first based on the faculty_name, and then query the course_id from the Course table based on the queried faculty_id. This problem can be effectively solved by using the join operator method shown in Figure 4.6.

# ## OfType (Conversion Purpose)

This operator method is implemented by using deferred execution. The immediate return value is an object that stores all the information that is required to perform the action. The query represented by this method is not executed until the object is enumerated either by calling its GetEnumerator method directly or by using foreach in Visual C#. An example coding of using this operator is shown in Figure 4.7.

The OfType<T>(IEnumerable) method returns only those elements in source that can be cast to type TResult. To instead receive an exception if an element cannot be cast to type TResult, use Cast<T>(IEnumerable).

```
var courseInfo = Courses
    Join (Faculty, c1 => d.course_id, o => o.faculty_id,
        Where ((i.faculty_name == "ComboName.Text),
        Select new
        {
            course_id = d.course_id
        }
    );
foreach (var cid in courseInfo)
{
    CourseList.Items.Add(cid.course_id);
}
```

**Figure 4.6** Example coding for the operator Join.