```
student.LastName, registration.StudentId, registration.CourseId,
registration.DateRegistered }).Join(grades,
joined => new { joined.StudentId, joined.CourseId },
grade => new { grade.StudentId, grade.CourseId },
(joined, grade) => new { joined.Id, joined.FirstName, joined.
LastName, joined.CourseId, joined.DateRegistered, grade.Grade
}});
```

Note: There is an important detail when doing multiple joins with method syntax. Since the projection is part of the Join method, any properties required in the second Join method 'must' be included in the projection result of the first Join call. In the above example, I had to include the StudentId property for this reason.

The left outer join is similar to inner join, with one difference. In addition to the result of the inner join, it also includes items from the first data source which don't have a match in the second data source. They are included once, with null values for data missing from the second data source.

| Id | FirstName | LastName |
|---|---|---|
| 1 | John | Doe |
| 2 | Jane | Roe |
| 3 | Max | Lane |

| StudentId | CourseId | DateRegistered |
|---|---|---|
| 1 | 101 | 2018-02-15 |
| 1 | 102 | 2018-02-15 |
| 2 | 102 | 2018-02-17 |

| Id | FirstName | LastName | CourseId | DateRegistered |
|---|---|---|---|---|
| 1 | John | Doe | 101 | 2018-02-15 |
| 1 | John | Doe | 102 | 2018-02-15 |
| 2 | Jane | Roe | 102 | 2018-02-17 |
| 3 | Max | Lane | (null) | (null) |

Figure 2: Left outer join

To achieve this in LINQ, a different approach is required. An operation called group join must be used instead of a regular join:

```
var query = from student in students
join registration in registrations
on student.Id equals registration.StudentId into
registrationsForStudent
from registrationForStudent in registrationsForStudent
select new { student.Id, student.FirstName, student.LastName,
```