
The order in which the columns are listed in the GROUP BY clause has no significance. The results would be the same if the clause were:

```sql
GROUP BY Student, GradeType
```

However, as always, the order in which columns are listed in the ORDER BY clause is meaningful. If you switch the ORDER BY clause to:

```sql
ORDER BY Student, GradeType
```

The resulting data is:

| GradeType | Student | AverageGrade |
| :--- | :--- | :--- |
| Homework | Hailey | NULL |
| Quiz | Hailey | 71.5 |
| Homework | Isabella | 84 |
| Quiz | Isabella | 93.5 |
| Homework | Peter | 88 |
| Quiz | Peter | 66 |

This looks a bit strange, because it’s difficult to determine at a glance that the data is really sorted by Student and then by GradeType. As a general rule of thumb, it usually helps if columns are listed from left to right in the same order in which columns are sorted. A more understandable SELECT statement would be:

```sql
SELECT
 Student AS 'Student',
 GradeType AS 'Grade Type',
 AVG(Grade) AS 'Average Grade'
FROM Grades
GROUP BY GradeType, Student
ORDER BY Student, GradeType
```

The data now looks like this:

| Student | Grade Type | Average Grade |
| :--- | :--- | :--- |
| Hailey | Homework | NULL |
| Hailey | Quiz | 71.5 |
| Isabella | Homework | 84 |
| Isabella | Quiz | 93.5 |
| Peter | Homework | 88 |
| Peter | Quiz | 66 |

This is more comprehensible, because the column order corresponds to the sort order.

There’s sometimes some confusion as to the difference between the GROUP BY and ORDER BY clauses. The main point to remember is that GROUP BY merely creates the groups. The ORDER BY still must be used to list the rows in a meaningful sequence.

## Selection Criteria on Aggregates

After data has been separated into groups via the GROUP BY clause, selection criteria become a bit more complex. When applying any kind of selection criteria to a SELECT with a GROUP BY, you must ask whether the criteria apply to individual rows or to the entire group. Whereas the WHERE clause handles selection criteria for individual rows, SQL provides a keyword named HAVING that allows selection logic to be applied at the group level.

Returning to the Grades table, let’s say we want to look only at grades on quizzes that are 70 or higher. The grades we’d like to look at are individual grades, so the WHERE clause can be used, as normal. Such a SELECT might look like this:

```sql
SELECT
Student AS 'Student',
GradeType AS 'Grade Type',
Grade AS 'Grade'
FROM Grades
WHERE GradeType = 'Quiz'
AND Grade >= 70
ORDER BY Student, Grade
```

The resulting data is:

| Student | Grade Type | Grade |
|---|---|---|
| Hailey | Quiz | 81 |
| Isabella | Quiz | 92 |
| Isabella | Quiz | 95 |
| Peter | Quiz | 74 |

Notice that quizzes with a score less than 70 aren’t shown. For example, we can see Peter’s quiz score of 74, but not his quiz score of 58.

To introduce the use of the HAVING clause, let’s say we want to display data for students who have an average quiz grade of 70 or more. In this situation, we want to select on an average, not on individual rows. This is where the HAVING clause comes in. We need to first group grades by student, and then apply selection criteria to an aggregate statistic based on the entire group. The following statement produces the desired result:

```sql
SELECT
Student AS 'Student',
AVG(Grade) AS 'Average Quiz Grade'
FROM Grades
WHERE GradeType = 'Quiz'
GROUP BY Student
HAVING AVG(Grade) >= 70
ORDER BY Student
```

The output is:

| Student | Average Quiz Grade |
|---|---|
| Hailey | 71.5 |
| Isabella | 93.5 |

This SELECT has both a WHERE and a HAVING clause. The WHERE ensures that we only select rows with a GradeType of "Quiz". The HAVING guarantees that we only select students with an average score of at least 70.

To take this example a step further, what if we wanted to add a column with the GradeType value? If we attempt to add GradeType to the SELECT columnlist, the statement will error. This is because all columns must either be listed in the GROUP BY or involved in an aggregate. Hence, if we want to show the GradeType column, it must be added to the GROUP BY clause, as follows:

```sql
SELECT
    Student AS 'Student',
    GradeType AS 'Grade Type',
    AVG(Grade) AS 'Average Grade'
FROM Grades
WHERE GradeType = 'Quiz'
GROUP BY Student, GradeType
HAVING AVG(Grade) >= 70
ORDER BY student;
```

The resulting data is:

| Student | Grade Type | Average Grade |
|---|---|---|
| Hailey | Quiz | 71.5 |
| Isabella | Quiz | 93.5 |

Now that we've added the HAVING clause to the mix, let's recap the general format of the SELECT statement with all the clauses used thus far:

```sql
SELECT columnlist
FROM tablelist
WHERE condition
GROUP BY columnlist
HAVING condition
ORDER BY columnlist
```

Remember that when employing any of the above keywords in a SELECT, they must be listed in the order shown. For example, the HAVING keyword must always come after a GROUP BY but before an ORDER BY.

## Conditional Logic in GROUP BY Clauses

In Chapter 8, “Conditional Logic,” we saw examples of the CASE expression in the *columnlist* of a SELECT statement as well as in the ORDER BY and WHERE clauses. When a GROUP BY clause is used in a statement, all expressions in the *columnlist* must either be present in the GROUP BY or involve an aggregate function. This means that when a CASE expression is used in a GROUP BY, the same exact expression must be used in the SELECT *columnlist*. To illustrate, let’s return to the Groceries data seen in the previous chapter:

| GroceryID | CategoryCode | Description |
| --- | --- | --- |
| 1 | F | Apple |
| 2 | F | Orange |
| 3 | S | Mustard |
| 4 | V | Carrot |
| 5 | B | Water |

In this example, we want to group by the category computed by the CASE expression—namely, Fruit, Vegetable, or Other. The objective is to produce a count of how many products are in each category. Here’s the statement:

```sql
SELECT
CASE CategoryCode
WHEN 'F' THEN 'Fruit'
WHEN 'V' THEN 'Vegetable'
ELSE 'Other'
END AS 'Category',
COUNT(*) AS 'Count'
FROM Groceries
GROUP BY
CASE CategoryCode
WHEN 'F' THEN 'Fruit'
WHEN 'V' THEN 'Vegetable'
ELSE 'Other'
END
```

The output appears as:

| Category | Count |
| --- | --- |
| Fruit | 2 |
| Other | 2 |
| Vegetable | 1 |

Notice that the same CASE statement is used in the *SELECT columnlist* and in the GROUP BY clause.

## Conditional Logic in HAVING Clauses

To illustrate the use of conditional logic in HAVING clauses, let's return to the HAVING clause example from earlier in this chapter. In that situation, we displayed data for students who had an average quiz grade of 70 or higher. The statement was:

```sql
SELECT
Student AS 'Student',
GradeType AS 'Grade Type',
AVG(Grade) AS 'Average Grade'
FROM Grades
WHERE GradeType = 'Quiz'
GROUP BY Student, GradeType
HAVING AVG(Grade) >= 70
ORDER BY Student
```

In this scenario, the WHERE clause selected quizzes. We declared a GROUP BY student and grade type and then applied the aggregate selection logic in the HAVING clause to enforce the restriction that we want only students with an average quiz of at least 70.

In this new example, we'll use a column in the data that was previously ignored—namely, the YearInSchool column. With this additional bit of information, we'll alter the previous statement to list students with an average grade of at least 70 if they're a Year 7 student, or an average grade of 75 if they're a Year 8 student. If they're not Year 7 or Year 8, we'll accept students with an average grade of 80. To accomplish this goal, we'll need to place a CASE expression in the HAVING clause. We'll also display the YearInSchool column, as follows:

```sql
SELECT
Student AS 'Student',
YearInSchool AS 'Year in School',
GradeType AS 'Grade Type',
AVG(Grade) AS 'Average Grade'
FROM Grades
WHERE GradeType = 'Quiz'
GROUP BY Student, YearInSchool, GradeType
HAVING AVG(Grade) >=
CASE
WHEN YearInSchool = 7 THEN 70
WHEN YearInSchool = 8 THEN 75
ELSE 80
END
ORDER BY Student
```

The HAVING clause states that the average grade must be greater than the number returned by the CASE expression. The CASE expression will provide a value of either 70, 75, or 80, depending on the value of the YearInSchool column. The result is:

| **Student** | **Year in School** | **Grade Type** | **Average Grade** |
| :--- | :---: | :---: | :---: |
| Isabella | 7 | Quiz | 93.5 |

Isabella is now the only student listed, because she is only person who satisfies the new criteria.
